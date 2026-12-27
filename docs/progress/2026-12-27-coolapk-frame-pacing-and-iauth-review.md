# 酷安信息流滚动卡顿采样与 iDroid iAuth 方案核对（2026-12-27）

## 1. 结论

用户反馈桌面与酷安（CoolMarket）信息流只有 30 多帧、图片多时明显卡顿。真机中断采样和 loader 计时日志显示瓶颈在合成器 backboardd 的 CPU 串行哈希：每次 Metal commit 都刷新全部 buffer-backed texture，其中约 245 个未变化纹理逐个走 `rows_hash()` 单链 FNV-1a。采样期间 `tl: mt` 的 refresh 平均约 21 ms/commit，encode+refresh 合计占满 1.1～1.9 个核·秒/秒，commit 频率被压到 14～30 次/秒。此前调高的 `cpufreq_boost=1800`、rush 2700 MHz、park 策略对该串行依赖链无效。

## 2. 采集证据

- 工具：`kern.annibale.prof_pid=0`、`kern.annibale.prof_on=1` 中断采样 49 秒（304,111 samples，lost 78,116，distinct 11,354），用 `xnu12377-local.bin` 的 symtab 符号化；`oem log` 取回 1,840,624 字节 loader 日志；`maps 39`、`maps 466`、`threads 466` 取回进程映射与线程。
- backboardd（PID 39）共 6,019 样本（user 3,885 / kernel 2,134）；user 样本中 2,738 个集中在 `0x1050087c4..0x1050087dc`，反汇编 `libannibaleair.dylib`（基址 `0x105000000`）落在 `_buffer_texture_upload+0x1c0` 内联的 8 字节 FNV 循环。
- loader 日志 48 个计时窗口、1,450 次 commit：encode 平均 25,615 µs（最大 87,911），refresh 平均 20,976 µs（最大 76,343），flush 平均 469 µs；`commit N took X ms` 中位 37 ms、最大 88 ms。
- `rwa buffer textures`：`1024 refreshes: 391 uploads, 250485 unchanged`（另一窗 `177 uploads, 91327 unchanged`），即每次 refresh 约 245 个 wrapper 被哈希，几乎全部未变。
- CoolMarket（PID 466）采样 9,582 样本（user 5,203 / kernel 4,379），自身也在等待渲染/缺页；主因仍在每帧合成提交的 21 ms 哈希，需修后复测应用侧。
- 原始日志与采样在本地 `out/diag-2026-12-27-cpu-appstore/`（prof-coolapk-3-global-raw.txt、loader-prof-3.log、maps-39.txt、maps-466.txt、threads-466.txt、sysctl-kern-annibale.txt），不入库。

## 3. 修复与验证范围

- 上游 `k90-port` 已合入 fork userland：`b7038e6`（合并 `c52e6a6`，带 Safe Mode 与 opt-in `/var/jb` 基础）；其 `air_metal_texture.inc` 的 `rows_hash()` 仍是单链 FNV。
- 提交 `fa186f6 air: hash buffer textures with four parallel FNV lanes`：每轮 32 字节、四路独立 FNV-1a lane，再以乘异或和 SplitMix64 收尾；保持所有字节变化敏感。独立主机测试对 0～1 MiB 多种长度逐位翻转验证，并在 x86-64 上测得 1.7～1.8 倍提速（4 KiB 0.0010→0.0006 ms，64 KiB 0.0140→0.0077 ms）；AArch64 的依赖延迟隐藏收益应更大，但未在本机测得。
- 尚未编译打包：`libannibaleair.dylib` 需 `tools/mk-mesa.sh`（arm64e、Xcode SDK、Mesa 26.2.5 与 theos 工具链），WSL 内不具备；手机仍运行官方 v0.3.6 的旧 `libannibaleair.dylib`。需在 macOS CI/开发机构建新库、更新 root.apfs 后重刷 boot_b，再以同一采样与酷安滚动验收帧率。
- 后续可选优化：`mirror_read()` 也含串行 FNV；减少每帧需哈希的 wrapper 数量或按页追踪 CPU 写入，可进一步降耗。

## 4. App Store / Apple ID 的 iDroid 方案核对

- `tiann/iauth`（`dev.idroid.ext.appleauth`，GPL-3.0）面向 iDroid（Android 上运行 iOS 27.2.1、iPhone14,7 模拟栈），依赖 `/var/jb`、dpkg/Sileo 与 TweakInject 注入；通过 `idroid-anisetted`（软件 Anisette/AMD/SAP-200 签名）、`idroid-nacd`（Unicorn 运行 macOS AppleAccount 做 iCloud Absinthe/NAC 验证）与 `AuthCompat.dylib` 的 AppleAccount/AuthKit/AMS/appstored/installd hooks 实现登录、浏览与明文 IPA 安装。
- 加密 App 仍不能直接运行：需用户自备同一 Apple 账号的 FairPlay 授权（Apple Silicon Mac `.fpauth` 或越狱 iPhone 16 字节 credential），由 `idroid-fairplayd` 离线按页解密；没有授权只能安装不能启动，且 iAuth 自身不生成授权。
- K90 当前 v0.3.6 用户态为 677a346（未含 c52e6a6 的 Safe Mode 与 opt-in `/var/jb` 基础）；仓库 v0.3.6 发布镜像没有 `/var/jb` bootstrap、dpkg 或可用 TweakInject/ElleKit 加载链，也没有 iAuth 所需的兼容 hooks。上游 12-27 的 FairPlay 文档明确 iAuth 式方案仍是 v0.3.6 之后的规划，未在 K90 实现；直接安装该 `.deb` 无法工作。
- 因此 App Store 登录与下载不是单点 bug，需按 iAuth 架构移植整套组件（启用 `/var/jb` + 软件 Anisette/NAC + Store/AuthKit hooks + 离线 FairPlay 自制授权导入）；涉及 GPL-3.0 的 iauth、苹果组件按需下载与用户授权文件，工作量和验证范围远大于本轮内核/调度调参。本轮未对 App Store 做代码修改或真机验证，待用户确认是否按此方案推进。
- 当前设备：已解除采样（`prof_on=0`、`prof_pid=0`、`tdump=0`），仍为自定义内核版 v0.3.6，本轮未重新刷机。
