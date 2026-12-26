# GitHub Actions macOS 内核构建与相机资料（2026-12-27）

## 1. 托管 runner 构建结果

- 仓库在 `ZXEB/hackios-redmi-k90-annibale` 的 `main` 增加 `.github/workflows/kernel-macos.yml`（`workflow_dispatch`），在 GitHub 托管 macOS runner 上构建 XNU 12377 内核。
- 实际成功的是 `macos-26-intel`：镜像 macOS 26.7.3（25G342），Xcode 26.6，iPhoneOS 26.5 SDK。`macos-26`、`xcode-27` 两个 arm64 标签的排队超过十分钟仍未被 runner 接收；`ubuntu-latest` 试跑在 `sw_vers` 处失败，只用于确认账号 Actions 正常。
- 首次在 `macos-26-intel` 上运行到 `xnu26/build-macos.sh exporthdrs installhdrs` 时，Makefile 调用 `nproc` 不存在（日志 `gmake: nproc: No such file or directory`、`exporthdrs Error 2`）。之后 workflow 用 Homebrew 安装 `make`（提供 `gmake`）和 `unifdef`，并生成一个调用 `/usr/sbin/sysctl -n hw.ncpu` 的 `nproc` 脚本加入 `PATH`。
- 修复后 run `51982660628`（提交 `4e72c18`）全部步骤成功，开始 `17:28:44Z`、完成 `17:45:34Z`，约 17 分钟。`xnu26/apply.sh` 应用了 115 个补丁，`mk-ath12k.sh` 编出 `ath12k.o`。

| 产物 | 字节 | SHA-256 |
|---|---:|---|
| `xnu12377-local.bin`（artifact 名 `xnu12377-local`） | 22,412,336 | `2f3d8e8de689223262724ce8691af5264703ac163e6379fa1be59cf91731fc2c` |

- 文件头为 `CF FA ED FE 0C 00 00 01`（thin arm64 Mach-O，DEVELOPMENT_ARM64_BCM2837）。版本字符串为 `Darwin Kernel Version 25.6.0: Mon Oct 26 12:50:44 CST 2026`，包含 `xnu-12377.121.6` 的固定构建日期与 `builder`，与 `xnu26/build-macos.sh` 默认的可复现参数一致。
- 该产物只含内核。用户态程序、Mesa、根盘 `root.apfs`、loader 封装（`tools/release/build-all.sh` 中需要 Docker 的部分）未在本轮 CI 中构建；本轮没有生成可刷写的 `boot-ios.img`，也没有连接真机验证。

## 2. 相机设备与挂线

iOS 26.6.2（23G90，V57）的 `AVCaptureSession.plist` 声明九个 `AVCaptureDevices`：Back Camera、Back Ultra Wide Camera、Back Dual Wide Camera、Front Ultra Wide Camera、Front Virtual Camera、Front Infrared Camera、Front Ultra Wide Metadata Camera、Front Virtual TrueDepth Camera、Microphone。`CMCapture.framework/V57` 资源只有 BackWide、BackSuperWide、Front 系列，没有长焦（Telephoto）的 DeviceInfo 或 IQTuning。超广角完成后可作为 `PortTypeBackSuperWide` 设备；长焦没有现成 V57 设备身份。

从设备树 `annibale.dts` 核对的四颗后摄/前摄：

| 节点 | 角色 | I2C | CCI | CSI PHY | MCLK | RESET |
|---|---|---|---|---|---|---|
| `qcom,cam-sensor0` | 广角主摄 OVX8000 | CCI0 | master 1 | 3 | MCLK1 GPIO 90 | GPIO 6 |
| `qcom,cam-sensor1` | 前摄 OV20B40 | QUPv3 SE9 `0x884000`，`0x10` | — | 4 | MCLK4 GPIO 93 | GPIO 7 |
| `qcom,cam-sensor2` | 超广角 OV08F | QUPv3 SE8 `0x880000`，`0x7a` | — | 2 | MCLK2 GPIO 91 | GPIO 3 |
| `qcom,cam-sensor3` | 长焦 OV50M | CCI1 `0xac7c000`，`0x44`（7 位） | master 0 | 1 | MCLK3 GPIO 92 | GPIO 113 |

超广角使用 PM8010M LDO（VIO 1.8V、VDIG 1.2V、VANA 2.8V）；长焦使用 PM8010M L1/L3/L5/L7 与 BOB2。现有驱动只初始化 CCI0 M1 与 SE9 bit-bang I2C，只有 CSIPHY3/4 的寄存器表，profile 仅 16 位地址/8 位数据格式，因此超广角与长焦都还需要各自的上电、总线、CSI/PHY 与 profile 写路径。

## 3. 广角/前摄供应商变体结论

- 从官改包 `odm/lib64/camera` 得到的 `_i` 与 `_ii` 模块在 `camsensor_v5.py` 解析下所有模式、上下电序列、初始化/stream/模式寄存器表完全相同，只有 `sensorName` 与 `source_sha256` 不同；同角色导出的 RWCTAB03 profile 只在头部 96–127 字节的来源哈希不同。
- `camsensor_profile.py`、内核 `cam_profile_validate()` 与用户态 `build.sh` 已接受两个变体（内核 `d5baa51`、用户态 `bb831ec`）。本轮 CI 内核（提交 `4e72c18`）已编入四摘要白名单。
- 手机实际拉取的模块文件名是 `annibale_aac_ovx8000_wide_i.bin` 与 `annibale_sunny_ov20b40_front_i.bin`，说明该机原厂为 `_i` 变体；`_ii` 支持是给另一供应商机型的适配路径。
