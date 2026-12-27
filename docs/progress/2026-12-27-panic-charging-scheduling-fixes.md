# 拔充电器重启定因、CDP 充电预算与默认调频调参（2026-12-27）

## 1. 拔线重启：MHI/QRTR 唤醒竞态导致内核 panic

在手机上运行 v0.3.6 时再次遇到拔充电器后重启，重启后从 `/private/var/db/panic.log` 取到上一轮日志（262,079 字节，仅本地保留）。日志末尾显示先出现 `MPSS crash reason (SMEM 421): sys_m_smsm_mpss.c:284:err fatal notification received from TZ`，随后内核 `FAULT: Unhandled implementation specific error pc=0xfffffff00763be4c lr=0xfffffff00763be48 esr=0x96001610 far=0x0`，最后 `PANIC (cpu 0)`。

对 v0.3.6 的 `payload/kernel.bin` 符号化后，调用链为 `modem_worker_thread → annibale_ipa_modem_stop → annibale_ipa_modem_stop_locked → annibale_qrtr.close → qrtr_close → qrtr_out_packet → ipcr_send`。崩溃指令在 `ipcr_send+0x15c`，是 `ldr w8, [x8, #0x18]`，即 `MHI_CHDB(n)` 宏读取 PCIe MHI BAR。原实现 `ipcr_send()` 只调用 `card_vote()` 即继续读 BAR；当 Wi-Fi 卡已进入 M2、链路进入 L1.2 时，这会产生同步外部异常。

上游 `k90-port` 已推进到 `9519c0dd`（在 `dc35de99` 之后合入一次性 NVRAM safe mode、MPSS SSR DSM 归还和 SMP2P epoch），其中仍没有修改 `mhi_pcie_fw.c` 的 `ipcr_send`。本次在 fork 内核先合并 `9519c0dd`（合并提交 `9c565a0`），再修复。另在复核失败路径时发现唤醒失败后 `mhi_pcie_awake_ready()` 初次调用者自己的唤醒票也应当归还（硬件失败路径保留一张永久票防止卡再次睡眠，因此 `card_sleep.votes == 1` 且后续调用立即拒绝），补了 `5641ffa mhi: release the IPCR send vote when the awake guard fails`：

| 提交 | 内容 |
|---|---|
| `cbed7a3 mhi: wait for the Wi-Fi card before IPCR doorbell reads` | 新增 `mhi_pcie_awake_ready()`：先检查之前是否已唤醒失败，再调用 `mhi_pcie_awake()`（`card_vote()` 并在卡被授予 M2 时等待 M0），确认未失败且未被授予 M2 才把投票交给 `ipcr_send`；发送失败或 TX 环满时通过 `mhi_pcie_rest()` 归还投票，已失败则后续直接返回 `EHOSTDOWN`，不再读 BAR。`test-mhi-card-sleep.py` 增加睡眠卡唤醒后保持投票、以及失败卡后续不再访问寄存器的回归用例。 |
| `5641ffa mhi: release the IPCR send vote when the awake guard fails` | 对齐 `mhi_pcie_awake_ready()` 失败路径：本次调用失败时 `mhi_pcie_rest()` 归还票；失败后永久票为 1，后续 `mhi_pcie_awake_ready()` 不再调用 `mhi_pcie_awake()` 或访问 BAR。MHI 睡眠宿主测试覆盖唤醒成功、`votes` 始终 0 或 1、失败后零寄存器读。 |
| `5641ffa mhi: release the IPCR send vote when the awake guard fails` | 对齐 `mhi_pcie_awake_ready()` 失败路径：本次调用失败时 `mhi_pcie_rest()` 归还票；失败后永久票为 1，后续 `mhi_pcie_awake_ready()` 不再调用 `mhi_pcie_awake()` 或访问 BAR。MHI 睡眠宿主测试覆盖唤醒成功、`votes` 始终 0 或 1、失败后零寄存器读。 |

## 2. 充电慢：电脑口被识别为 CDP，输入限流写死 900 mA

诊断报告中 `xm_type=2`（`XM_CDP`），`contract` 为 5 V / 900 mA，`icl=900`、`ichg=900`，实测 `ibus_ma` 约 891 mA，正好顶在输入限流上；电池温度约 35～39 °C 正常、无故障计数。根因是 `annibale_charger_policy.inc` 的 `charge_inputs[XM_CDP]` 仍沿用小米原厂表的 900/900，而 USB BC1.2 的 CDP 允许最高 1.5 A；PC 数据口的策略因此比同表的 DCP（1500/2000）还低。

提交 `b34c3ae charging: raise the CDP 5 V budget to the BC1.2 1500/2000 mA pair` 将 CDP 的输入/充电预算改为 1500/2000 mA，并把 5 V 适配器契约电流同步报告为 1500 mA；现有的 `port_icl_cap_ma`/`port_ichg_cap_ma` 显式端口上限、RPMh/电源协议协商、热保护、JEITA、OVP 与故障隔离均保持优先。若电脑口实际只能提供 500 mA，PMIC 的 AICL/VBUS 跌落保护仍会收回电流；换用支持更高功率的 USB-C PD 电源可进一步验证上限。

## 3. 调度偏保守：默认调频参数与启动加速

原默认值：`cpufreq_boost=1500`（触摸底线 1500 MHz、保持 300 ms）、`cpufreq_rush=50%`、`cpufreq_rush_mhz=2500`、`cpufreq_overrun=2`、`launch_boost=0`（冷启动大核提速关闭），`cpufreq_park=1`。提交 `943607d sched: make default CPU frequency boosts more aggressive` 将默认值调整为：

| 参数 | 原值 | 新默认 |
|---|---:|---:|
| 触摸/交互底线 `BOOST_MHZ` | 1500 MHz | 1800 MHz |
| 触摸底线保持 `BOOST_MS` | 300 ms | 500 ms |
| 赶工触发点 `cpufreq_rush` | 50% | 40% |
| 赶工时钟下线 `cpufreq_rush_mhz` | 2500 MHz | 2700 MHz |
| 迟帧一次提档级数 `cpufreq_overrun` | 2 | 3 |
| 冷启动大核提速 `launch_boost` | 关闭 | 默认开启（仍限 1.5 s、仅前台 `.app` 主线程、受热保护拒绝） |

所有参数仍可由原有启动参数和 `kern.annibale.cpufreq_*` / `launch_boost` sysctl 关闭或调整；大核停用策略（`cpufreq_park`）保持不变。`adreno8_governor` 维持 0，因为上游同一轮 A/B 实测切换为 1 会让桌面滑动由约 110 fps 降到约 99 fps。

## 4. 复核范围

- 宿主测试（一）：`test-mhi-card-sleep.py`（含 ipcr 唤醒成功与失败后拒绝用例）、`test-annibale-charger-policy.py`（9 组通过）、`test-annibale-charger-probe.py`、`test-annibale-launch-boost.py` 通过。
- 宿主测试（二）：`test-battery-temperature.py` 的 CDP 预期已由 900/900 更新为 1500/2000，但 WSL 缺少 macOS CoreFoundation/IOKit 框架无法在此构建。
- 宿主测试（三）：`test-annibale-cpufreq.py` 在裸 WSL 上因 `__printflike` 与 AArch64 内联汇编 `chain_mhz` 需专用适配；本次在 WSL 以 clang 并用临时副本屏蔽 `chain_mhz` 内联汇编后已跑通更新后的全部断言（`annibale cpufreq: ok`）。测试文件本身只做了期望值同步，提交为 `1e31f82 tools: sync cpufreq host tests with the more aggressive defaults`。
- 内核编译：GitHub Actions run `52061724188`（head `1154ffc`，workflow `kernel-macos.yml`，runner `macos-26-intel`）全部步骤成功。产物 `xnu12377-local.zip` 7,945,003 字节，解压得到 `xnu12377-local.bin` 23,207,592 字节，SHA-256 `9ed5a560dd69538bcec27343c7cf1d0459695d694bd95808e9c0a069b166f262`（官方 v0.3.6 内核为 23,240,392 字节，`295cee16...`）。Mach-O 64-bit arm64，含 `_adreno8_return_quiesce` 与 `ANNIBALE_BOOT_DEFAULTS`，CI 编译对应内核源码 `5641ffa`。
- 合成镜像（尚未刷入手机，当前手机仍是官方 v0.3.6 用户态/内核）：`out/v0.3.6-fixes-boot/boot-ios.img` 100,663,296 字节，SHA-256 `0c84045ec933c608b84538e428f01849473699a3975d6e803705ddb5b8b21dc9`；配套 `root.apfs` 37,007,360 字节，SHA-256 `1198df8e48ff12ffde2aa2622d205e5b973c4829b33503307cc900a49e4a5265`（与官方 v0.3.6 root 镜像一致），`out/v0.3.6-fixes-boot/manifest.json` 记录本次本地内核替代与校验值。镜像用替换了 `payload/kernel.bin` 的 v0.3.6 release 副本及本机固件/出厂 Wi-Fi 地址重新封装。
- 刷机与真机回归尚未执行：待用户确认后从 xnuloader 进 LK fastboot，将 `boot-ios.img` 写入 `boot_b` 并 `set_active b`，保留 Android `boot_a` 回滚路径，再在真机上依次验证拔充电器不重启、USB CDP 充电电流是否升到约 1.4–1.5 A、亮屏滑动帧率与发热情况。
