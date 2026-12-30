# 一加平板 3 Pro（12GB + 256GB）适配 UniXNU / macOS 27.3 说明

> 目标设备：一加平板 3 Pro **12GB RAM + 256GB UFS** 版本（国行目标型号 `OPD2513`，代号 `iceland`，SoC `SM8850P`）。
> 目标系统：**macOS 27.3（`26C5035r`，`arm64e`）**，使用 UniXNU **Format 2** 构建体系。
> 这不是普通 Android 内核或 APK，而是让平板通过自研引导链启动 XNU/Darwin（macOS）内核。

**当前进度状态（务必先读）**
- 已完成：12+256 板级源码适配、内嵌 SoC feed、UEFI 12GB 内存映射补丁、macOS GitHub Actions 工作流、只读采集与固件打包脚本。
- 本地已通过（Windows 侧）：全量 **185 个 XNU 补丁**序列解析与全量 `git apply` 实证（干净 XNU 树 0 失败）、`unixnu defconfig` 与 `release --check --no-deps` 通过、UEFI 补丁 `git apply --check` 通过、Python/YAML/Bash/PowerShell 语法检查及打包器合成数据回环测试通过。
- **尚未完成**：完整交叉编译（本机 Windows 无 macOS/Xcode/dtc 工具链）与真机启动测试。请按本文流程用 GitHub Actions 云端编译；如编译报错，把日志包发回来继续修。

---

## 1. 精确匹配的构建栈（全部钉死提交，不要随手升级）

| 组件 | 版本 / 来源 | 说明 |
| --- | --- | --- |
| UniXNU 核心 | `484b8a6c688ff05271750ee98a81ebfb4a422453` | 与官方板级 `ed9dc17` 时间线匹配（2026-12-22）。`arch` series 已含 24 位 MPIDR/SMP 16 核补丁与 Wi-Fi 关联事件补丁。 |
| 本板级仓库基线 | 上游 `UniXNU/UniXNU-iceland` `ed9dc17c91cfc994d755c8bc76c2de70aed3c20d` + 本分支改动 | 官方 16+512 基线上的 12+256 重适配。 |
| SoC feed | **内嵌在 `soc-feed/`**（`feeds.toml` 写 `local = "soc-feed"`） | 无需再建第二个 GitHub 仓库。含 UFS DTS 节点名与 `apps_smmu` 修正。 |
| UEFI（Mu-Silicium） | 官方 `UniXNU/uefi-iceland` 提交 `76af4c5b70de883360a86f5a81f2214bd151ebad` + `patches/uefi/uefi-iceland-12gb.patch` | CI 自动克隆并 `git apply` 打补丁，**不需要你 fork UEFI 仓库**。 |
| `UniXNU-sheng` 源码 | `1b09355ba2d2ddff138573d483cca2ad27b5903f` | 提供 `Ath12kWifi`、`ShengHidInput`、`QcaBluetooth`、`QcomDwc3`、`QcomIris` 五个子模块源码（CI 自动克隆并初始化，含嵌套 `QcomIris/deps/linux`）。 |
| IPSW 系统镜像 | `UniversalMac_27.3_26C5035r_Restore.ipsw` | 构建器按 `board.toml` / profile 里的 Apple CDN 地址自动分段拉取，不需要你提供 macOS 安装包。 |

> 为什么不用 Lolip-Box fork 默认的旧核心 `46e7331` 或最新 `main`？
> 本板级补丁序列按 `484b8a6` 对齐：旧核心缺少核心层已内置的补丁，最新核心有 6 处冲突（如 `iceland-4k-39bit-va`、`iceland-arm64e-ptmf-workloop`）。本分支已对冲突项做删重和重新定基，实测 185 个补丁全部干净应用。

---

## 2. 针对 12GB+256GB 做了哪些改动

1. **DRAM 高区 12GB 映射（避免 16GB 内存布局在 12GB 机器上踩越界内存）**
   - `dts/iceland.dts`：`memory@8c0000000` 为 `0x8c0000000 + 0x240000000`（高区 9 GiB），`board.toml [payload] dram_size = "0x240000000"` 与之保持一致（核心 ADT 构建器会强制比对两者）。
   - UEFI 补丁：`MemoryMapLib` 的 `High_RAM` 改为起始 `0x8C0000000`、长度 `0x23FDBF000`（高区到物理顶 `0xB00000000` 前再留 2 MiB 保护），`Opd2513UfsLogDxe` 的 `InMappedRam` 高区上限同步收紧到 `0xAFFDBF000`。
2. **Plan-B 双系统 84 GiB `unixnu` 分区布局**
   - `board.toml [userdata]`：`first_lba = 39833595`，`last_lba = 61853690`（LBA 单位 4096 字节，容量 **84.0 GiB**），对应的 plan-B 设计是 Android `userdata` 缩到 `4444908..39833594`（135.0 GiB）。
   - `patches/xnu-12377/iceland-dynamic-unixnu-gpt.patch`：`OPD_UNIXNU_MIN_SECTORS` 从 140 GiB 降到 **32 GiB**，使 84 GiB 分区通过最小容量检查；内核运行时按 GPT 分区标签 **`unixnu`** 查找分区并校验 LBA 1 的 GPT 边界，不盲信编译期固定 LBA。
   - `package/power/IcelandBootBSwitch.c`：删除硬编码总扇区数 `124444672`，改为先读 **LBA 1 主 GPT 头**解析 `backup LBA`，再按 `backup LBA` 动态读备份 GPT 分区表——256GB 和 512GB 盘都能正确定位，不再套 512GB 扇区数。12GB 分支把 macOS→Android 回切目标改为当前活跃槽 `_a` 的 LUN4 `boot_a` 分区；设备节点 `/dev/iceland_bootb` 名称保留兼容，open 时按 GPT 标签 `boot_a` 与 96 MiB 大小校验，LBA 从 GPT 动态读取。
   - `package/IcelandSourceStorage.cpp`：持久 Data overlay 预留改为 **64 GiB + 64 MiB guard**（`kDataOverlayReserve = 16777216 + 16384` 个 4K 扇区），`data_gib = 64`。
3. **首启稳定性与构建兼容处理**
   - `[payload.runtime] gpu_addon = false`：首启里程碑使用 `NativeLegacyDisplay`（GOP 软件渲染）显示桌面，不带 `NativeMetal` 用户态 GPU 插件（内嵌最小 SoC feed 里没有完整 `Sm8850Platform` Metal kit）。Adreno 840 内核驱动脚本仍会构建。
   - `panic_screen = false`：避免 panic screen 代码放不进内核 padding cave 导致链接失败。
   - 重定基 `iceland-4k-39bit-va.patch` 与 `iceland-arm64e-ptmf-workloop.patch`；去掉与核心重复的 Wi-Fi 事件补丁；SoC 层不叠加旧 `native-smp-secondary.patch`（核心已含 Aff2 MPIDR 补丁）。
   - `package/build-iceland-adreno840.py` 支持环境变量 `ICELAND_ALLOW_FW_MISMATCH=1`（哈希不符时打印实际 SHA-256 后继续构建）。
   - 补了 `board.toml [bootimg] dtb = "../device-tree/hardware.dtb"`：修复在钉死的核心 `484b8a6` 下执行 `unixnu bootimg` / `unixnu release` 时因未显式传 `--dtb` 而报 `device tree not found` 的问题。
   - 本仓库自带 `.github/workflows/build-12g-macos.yml`，无需修改核心仓库源码即可云端构建。

---

## 3. 第一步：在电脑上采集实机信息、打包固件（都不改平板数据）

准备：电脑安装好 **Android platform-tools（`adb`）**；平板开启 USB 调试并授权电脑。
- **只读采集不需要 Root 也能跑大部分项**，但读取原始 GPT 头需要 Root（Magisk）才能给精确 LBA 表。
- **提取固件必须有 Root（Magisk）**，因为 `/vendor/firmware` 和 `/odm` 下部分文件普通 shell 不可读。

### 3.1 只读采集型号 / 当前槽位 / UFS 容量 / GPT（推荐先做）

Linux / macOS / Windows Git Bash（仓库根目录执行）：
```bash
bash scripts/12g/collect-device-info.sh --out my-tablet-info
```
也可以把生成的 `device-info.txt`、`gpt-parsed.txt` 发给协助者核对。脚本只执行 `getprop`、`cat`、`ls`、`dd if=/dev/block/sda` 只读流式导出到电脑，**绝不写分区、不切槽、不刷机**。

请重点核对并确认这四件事再进入刷机阶段：
1. `ro.product.model` 是 `OPD2513`（国行）还是 `OPD2514`（海外版——本适配针对 `OPD2513` / `OP6547L1`）。
2. `ro.boot.slot_suffix`（当前实机实测活跃槽为 **`_a`**，切勿刷写 `_a` 的 `boot`/`init_boot`/`vendor_boot`；`_b` 槽也存在有效 Android 镜像但刷前仍需核实状态）。
3. UFS 逻辑扇区大小（应为 `4096`）和总扇区数（目标参考值 `61853696`）。**如果总扇区数不是 61853696，`board.toml` 和 plan-B 的固定 LBA 必须重新计算！**
4. 实机 GPT 里是否已有 `unixnu` 标签分区、`userdata` 是否已缩小，以及 `rawdump` 等分区的实际起止 LBA（上游的 `rawdump` 校验假设在部分批次可能不同）。

### 3.2 提取并打包 5 个编译期闭源固件

方式 A（Windows 原生 PowerShell 5.1+，推荐 Windows 用户）：
```powershell
powershell -ExecutionPolicy Bypass -File scripts\12g\pack-firmware.ps1 -OutFile opd2513-firmware.tar.gz
```

方式 B（Bash，支持 Git Bash / macOS / Linux）：
```bash
bash scripts/12g/pack-firmware.sh --out opd2513-firmware.tar.gz
```

打包器会生成：
```text
inputs/gpu-fw/gen80200_gmu.bin
inputs/gpu-fw/gen80200_sqe.fw
inputs/gpu-fw/gen80200_aqe.fw
inputs/gpu-fw/gen80200_zap.mbn
inputs/touch-fw/FW_NT36536_HUAXING.img   # 自动在 /vendor/firmware、/odm/firmware 等路径查找
SHA256SUMS.txt
manifest.json
```
> 关于 GPU 固件哈希：`build-iceland-adreno840.py` 里的默认 `EXPECTED_FIRMWARE` 哈希**已经实测固定为你这台平板（`OPD2513_11.C.18_1180_202612051604`）的真实固件哈希**（gmu `259c6a9f…`、sqe `cc4d4162…`、aqe `e5c3ac2a…`、zap `6b2a536c…`），触控固件实测来自 `/odm/firmware/tp/25926/FW_NT36536_HUAXING.img`。因此工作流默认**严格校验**（`allow_fw_mismatch` 默认 `false`）。若以后你给平板 OTA 升级了 ColorOS 版本导致固件更新，勾选 `allow_fw_mismatch = true` 就能继续构建并在 Summary 里看到新哈希。

---

## 4. 第二步：推到私有 GitHub 仓库并上传固件 Release

### 4.1 为什么只需推一个仓库，且建议设为 Private

- SoC feed 已内嵌到 `soc-feed/`，UEFI 修改以补丁文件携带，**你只需要把本仓库 `UniXNU-iceland-12g` 推到 GitHub**。
- 固件文件受厂商版权约束且属于设备专有 blob，**绝对不要提交进 Git 仓库**（`.gitignore` 已忽略 `*.bin`、`*.fw`、`*.mbn`、`*.img` 等常见固件后缀）。
- 固件压缩包通过 GitHub **Release 附件**或私有直链传给 Actions 下载。

### 4.2 推送代码（在本目录执行）

GitHub 网页上新建一个 **Private** 空仓库（例如 `UniXNU-iceland-12g`，不要勾自动生成 README），然后：
```bash
git remote add origin https://github.com/<你的GitHub用户名>/UniXNU-iceland-12g.git
git branch -M main
git push -u origin main
```
（当前分支 `iceland-12g-256` 改名 `main` 推送即可；不推送也可以推 `iceland-12g-256` 分支并在该分支触发 workflow。）

### 4.3 上传固件到 Release

1. 在刚建好的仓库网页点 **Releases → Draft a new release**。
2. Tag 填 `firmware-v1`（点击 Create new tag），Target 选 `main`，标题随意填，例如 `OPD2513 firmware`。
3. 把 `opd2513-firmware.tar.gz` 拖到附件框上传，点 **Publish release**。
4. 注意 `firmware-v1` 这个 Release **不能是 Draft（草稿）状态**，否则 `gh release download` 默认找不到它。

> **GitHub 额度提醒（重要）与推荐的免费组合方案**：本工作流使用 **`macos-26`**（Apple Silicon macOS runner）。
> - **公开仓库**的标准 hosted runner（含 macOS）**完全免费、不限分钟**；**私有仓库**的 macOS runner 按 Linux 的约 **10 倍**消耗 GitHub Actions 免费分钟额度（Free 账号每月 2000 分钟只折合 200 分钟 macOS 时间，远不够一次数小时的编译）。
> - 本仓库代码里**没有任何闭源固件**（固件只通过 Release/URL 下载），因此强烈推荐对新手用这个省钱组合：
>   1. **仓库 A（Public 公开）**：推送本板级代码仓库（只含代码和补丁），Actions 编译在这里免费跑。
>   2. **仓库 B（Private 私有，例如 `opd2513-firmware-private`）**：在里面建 Release `firmware-v1` 上传 `opd2513-firmware.tar.gz`，固件不公开。
>   3. 在 GitHub 网页头像 → **Settings → Developer settings → Personal access tokens → Fine-grained tokens** 创建一个 Token：Repository access 只选仓库 B，Permissions 只给 **Contents: Read-only**（有效期建议 30 天）。
>   4. 在**仓库 A** 的 **Settings → Secrets and variables → Actions** 添加 Secret：名称 `FIRMWARE_TOKEN`，值填上面那个 Token。
>   5. 触发 workflow 时把输入 **`firmware_repo`** 填成仓库 B 的 `owner/仓库名`（例如 `zhangsan/opd2513-firmware-private`）。工作流会优先用 `FIRMWARE_TOKEN` 去私有仓库 B 下载固件（Token 不会写进任何日志），代码仓库 A 保持公开免费编译。
> - 如果你用**全私有仓库**方案，请确认账号 Actions billing 有充足付费余额；不要直接拿 Free 账号的免费额度跑私有 macOS 编译。

---

## 5. 第三步：Secrets 与 Workflow 参数

在仓库 **Settings → Secrets and variables → Actions** 配置：

| 名称 | 类型 | 必填？ | 说明 |
| --- | --- | --- | --- |
| `UNIXNU_UNIQUE_CHIP_ID` | Secret | 否 | 平台身份种子（1–16 位非零十六进制）。不设时默认用 workflow 输入 `unique_chip_id`（默认 `00000001`）。想自定义可填 `openssl rand -hex 8` 生成的值。 |
| `FIRMWARE_TOKEN` | Secret | 仅“公开代码仓库 + 私有固件仓库”方案需要 | 对私有固件仓库有 Contents 只读权限的 fine-grained PAT。设置后固件下载优先使用它，否则使用本仓库自带的 `github.token`。 |
| `UNIXNU_LAB_PASSWORD` | Secret | 强烈建议设 | 首次生成的 macOS Data 卷里本地管理员 `unixnu` 的密码。**不设时核心默认密码为公开字符串 `password`，且开启自动登录和跳过 Setup！真机进桌面后请立刻改密码。** |
| `UNIXNU_LAB_USER` | Repository variable | 否 | 默认用户名 `unixnu`，如需改用户名可在此配置（Variable 而非 Secret）。 |

进入 **Actions → Build OPD2513 12G+256G (macOS 27.3) → Run workflow**，可填参数：

| 输入项 | 默认值 | 建议用法 |
| --- | --- | --- |
| `preflight_only` | `false` | **强烈建议先勾选跑一次**（不下载固件和 IPSW，几分钟内验证仓库拉取、子模块、补丁序列与配置解析）。 |
| `firmware_release_tag` | `firmware-v1` | 上一步建好的固件 Release 标签。 |
| `firmware_repo` | 空（默认当前仓库） | 填 `owner/私有固件仓库名` 可从另一个私有仓库的 Release 拉固件（配合 Secret `FIRMWARE_TOKEN` 使用）。 |
| `firmware_url` | 空 | 如果固件在别处有带签名的临时 HTTPS 直链，填这个（优先级高于 Release tag，日志中会自动打码）。 |
| `unique_chip_id` | `00000001` | 默认平台种子，设置了 Secret 时会被 Secret 覆盖。 |
| `allow_fw_mismatch` | `false` | 默认严格匹配你本机固件哈希；若 OTA 后固件变了再勾 `true` 放宽并在日志里看新哈希。 |
| `data_seed_url` | 空 | 可选：填入之前某次构建产出并长期保存的 `data-seed.dbr` 下载 URL，强制复用旧种子（保持持久 Data 兼容）。 |
| `build_userdata` | `false` | 是否额外构建 `SHNGROOT` 的 `userdata-root.img`（要额外拉取/解出约几十 GB 的系统卷镜像，并做 zstd 压缩）。首次试启动建议先 `false`，优先验证 `boot.img`。 |
| `core_ref` / `sheng_ref` / `uefi_ref` / `xcode` | 已钉死的验证版本 | 排错迭代时一般保持默认，不要随便追新。 |

超时上限设置为 **360 分钟**（6 小时），与上游官方 macOS 构建一致。

---

## 6. 第四步：产物说明与测试顺序

每次运行会按实际完成情况上传以下 Artifacts（在 Actions 页面底部下载）：

1. **`iceland-12g-images-<run>`**（保留 14 天）——核心产物包：
   - **`boot.img`**：核心标准构建器产出的 Android boot header **v4** 镜像（`BootShim + UEFI FD` gzip 压缩 + 尾部 DTB，`payload.img` 放在 Android ramdisk 槽）。
   - **`boot-opd2513-embedded.img`**（额外生成）：专为 OnePlus Android 16 ABL 准备的 **v4 内嵌 FAT trailer** 版本。
     - 背景：部分 OnePlus ABL 在 `fastboot boot` 时会改写/忽略 boot ramdisk（上游 issue #3）。
     - 原理：官方 `uefi-iceland` 内置了对应支持（提交 `82bc5b39`、`d7dc7933`）：`BootShim` 把 FD 末尾（即 trailer 起点）的物理地址写进 `0xC6C00000` cookie，`Opd2513UfsLogDxe` 在该地址校验 `"OPD2513P"` 头并把后面的原始 FAT 发布成只读 `BlockIo`。
     - 布局：`gzip(BootShim + FD + [u64 "OPD2513P" magic][u64 FAT size][FAT 数据]) + DTB`，Android ramdisk 槽留空，ABL 无可改写对象。同时 ARM64 header 的 `image_size` 已包含 trailer 长度，保证 ABL 完整拷贝。打包脚本自带字节级解包回验。
   - `payload.img`、`kernel.macho`、`package.manifest.json`、`boot.json`/`payload.json`（如已产出）。
   - `data-seed.dbr`（如已生成）：本次安装使用的 macOS APFS Data 种子。**请下载并长期保存一份**。持久化 Data overlay 绑定的是种子的内容哈希（`seedHash`），不是只看 UUID；以后换种子时旧 overlay 不会被错误套用（会按非匹配种子保护逻辑退回易失/只读行为）。Actions 缓存也会保留它，但缓存不是永久备份。
   - `READ-ME-BEFORE-FLASHING.txt`：安全提醒。
2. **`iceland-12g-logs-<run>`**（保留 7 天）：脱敏后的构建文本日志（替换 Secret/带 token URL）。**编译报错时优先下载这个发给我。**
3. **`iceland-12g-userdata-<run>`**（仅当勾选 `build_userdata` 且构建到该步，保留 5 天）：`userdata-root.img.zst` 切成的 4 GiB 分卷 `userdata-root.img.zst.part-*`、`userdata-root.json` 和 `SHA256SUMS.txt`。

---

## 7. 真机测试前的安全红线（务必逐条读完）

### 红线 1：绝对不要执行 `userdata-root.json` 里的 `flash_command`

核心 `userdata.py` 自动生成的 `userdata-root.json` 会写：
```json
"flash_command": "fastboot flash userdata .../userdata-root.img"
```
这是核心通用生成器写死的分区名，**它不知道我们采用的是 plan-B 独立 `unixnu` 分区方案**。
- `userdata-root.img`（`SHNGROOT` 格式，装的是 macOS OS/SystemOS/App 原始卷窗口）在 plan-B 下应该属于 **GPT 标签为 `unixnu` 的分区**，而**不是** Android 的 `userdata`（`sda15`）分区！
- 如果直接执行 `fastboot flash userdata ...`，会把 macOS 根镜像写进 Android 的 `userdata`，**直接毁掉 Android 数据并可能破坏系统引导数据**。
- 同样，**首次试机不要刷写任何 `boot_*` / `vendor_boot_*` 分区**（你当前活跃槽是 `_a`，`_b` 也存有原厂/另一套 Android）。先在 Android 正常进入 fastboot 后用 `fastboot boot` 临时启动测试（不写入任何分区）：

```bash
# 在 fastboot 模式下（建议先执行 fastboot getvar current-slot 确认当前槽）
fastboot boot boot.img

# 如果 ABL 吞掉 ramdisk 导致直接退回 fastboot 或找不到启动项，再试：
fastboot boot boot-opd2513-embedded.img
```

### 红线 2：plan-B 缩小 `userdata` 会清空 Android 用户数据

- 把 `sda15`（`userdata`）从原大小缩到 LBA `4444908..39833594`（135 GiB），再在尾部腾出 `39833595..61853690`（84 GiB）建 `unixnu` 分区，属于**破坏性 GPT 重分区操作**，Android 原 `userdata` 文件系统会被截断，数据**无法保留**，需提前完整备份并在重分区后重刷/重置 Android。
- 在没拿到你实机 `collect-device-info.sh` 采集结果（特别是型号、`sda` 总扇区数、完整 GPT、`rawdump` 起止 LBA、BL 解锁状态）之前，**本交付不会、也不应该给你生成改 GPT 的脚本或命令**。
- 原厂分区的备份：在动 GPT 之前务必用 Root 备份 `boot_a`、`boot_b`、`vendor_boot_a/b`、`dtbo_a/b`、`super`（或关键元数据）和 `userdata` 里重要数据，确认 Recovery / fastboot 刷回通道可用。

### 红线 3：首轮启动的预期管理

- 首启走的是软件渲染桌面（GOP/NativeLegacyDisplay），不带完整 GPU Metal 加速插件；目标是验证内核引导、UFS 根挂载、显示、触控/基本驱动跑起来。
- 内核里持久 Data overlay 的 UFS GPT 检查函数 `native_ufs_store_gpt_check` 返回值只做诊断统计，不阻止启动；`PersistOverlay` 遇到空白存储或首次启动时默认不会擅自擦写格式化存储，具体落盘行为以首轮串口/日志屏/持久日志（仓库内有 UFS log / 心跳设计）实测为准。
- 崩溃重启保护：板级固件 `defines` 里有 `OPD2513_UFS_AUTOREBOOT = "0"`，内核参数带 `opd2513-panic-reboot=1`（panic 后的看门狗/自动复位行为首测时注意观察，必要时用当前 `_a` 槽 Android 恢复（macOS 回切目标）；`_b` 槽仍保留有效 Android 作为备用）。`_b` 槽原厂 Android 未被覆盖时，长按电源强制重启一般即可回到 Android 快充/fastboot。

---

## 8. 首次安装后如何复用同一个 Data 种子

- 工作流用固定 `--volume-uuid`（取自 `configs/iceland_macos_defconfig` 中的 `0D5A03BA-...`）和 `--gib 64` 生成种子，并通过 `actions/cache` 以固定 key 保存；首次生成成功后会**立即写入缓存**，即使后面内核编译失败，下次重跑也会复用同一个种子。
- 如果换电脑、清缓存或跨仓库迁移，从 Artifacts 下载之前保存的 `data-seed.dbr`，传到安全位置（比如该私有仓库的另一个 Release 资产），把它的下载 URL 填到 workflow 的 `data_seed_url` 输入即可。

---

## 9. 编译失败时怎么把信息发回来

1. 如果 `preflight_only` 或补丁阶段失败：直接把该步骤网页日志最后 100 行复制出来。
2. 如果是完整构建失败：在 Artifacts 里下载 **`iceland-12g-logs-...`** 压缩包（里面是所有 `*.log`），或者把失败步骤名（例如 `Build kernel...`、`Prebuild Ath12k...`、`Pack OnePlus ABL...`）连同报错尾部贴出来。
3. 若固件哈希报错且你不想放宽：把日志里打印的实际 4 个 `gen80200_*` SHA-256 发来，或确认 workflow 勾选 `allow_fw_mismatch = true`。
