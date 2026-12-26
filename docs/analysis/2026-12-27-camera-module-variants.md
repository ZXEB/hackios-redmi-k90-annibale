# 相机传感器供应商变体与长焦、超广角模块资料（2026-12-27）

## 1. 结论

- 后摄广角（OVX8000）与前摄（OV20B40）各有两种供应商变体。同一角色两种变体的 V5 模块解析结果只在模块名称和 `source_sha256` 上不同，模式、上下电序列、初始化、模式、stream on/off 寄存器表完全一致。
- 原先 `camsensor_profile.py`、内核 `cam_profile_validate()` 和用户态 `build.sh` 只接受作者测试机的 `_i` 变体。本轮已放开到同角色两个变体，使 `_ii` 机器的广角主摄与前摄使用同一路径。
- 长焦（OV50M tele3x）与超广角（OV08F ultra）模块已从官改包的 `odm` 分区提取并离线解析。内核驱动和用户态尚未为它们实现上电、探测、profile 与设备注册，本轮不包含未经真机验证的启用逻辑。真机当前未连接电脑，本轮结果均为离线校验。

## 2. 模块对比与摘要

来源：工作区官改包 `super.img` 内的 `odm_a`（EROFS），`odm/lib64/camera/com.qti.sensormodule.annibale_*.bin`。工作副本保存在本地 `fw-tele-ultra/`，不入库。

| 角色 | 变体（模块名） | 模块字节 | 导出 profile 字节 | profile SHA-256 |
|---|---|---|---:|---:|
| 前摄 mode 4 | `annibale_sunny_ov20b40_front_i` | 156,424 | 6,440 | `c8e107dfc7599128b2b1e1ef9661cf6293f6f7c7b5d30984087e986fd0ae1f08` |
| 前摄 mode 4 | `annibale_aac_ov20b40_front_ii` | 156,405 | 6,440 | `89183852c288a57a23bdc419fdacfd54f2b24235261a4ada86449bd2278a7c6d` |
| 后摄广角 mode 24 | `annibale_aac_ovx8000_wide_i` | 1,852,334 | 16,136 | `832735462be3fe1226a23601b41ce7dd5325274962ff9b17e690c39fa3d4af9e` |
| 后摄广角 mode 24 | `annibale_ofilm_ovx8000_wide_ii` | 1,852,347 | 16,136 | `8e23865365f5eeb5dc392bfb03be99f630a5c17e8e0b46e2b5ad0ba3126e98e8` |

同一角色两个导出 profile 只在头部偏移 96–127 的 `source_sha256` 字段不同，其余字节一致。`_ii` 角色仍分别使用各自的模块来源哈希写入 profile，内核按摘要白名单接受四个导出结果。

## 3. 改动落点

| 仓库 | 文件 | 内容 |
|---|---|---|
| 内核 | `tools/camsensor_profile.py` | 增加 `FRONT_SOURCE_VARIANTS`、`BACK_SOURCE_VARIANTS`，按角色接受两个供应商模块来源哈希。 |
| 内核 | `xnu/files/bsd/dev/annibale/annibale_camera_profile.inc` | `cam_profile_validate()` 的前摄、广角摘要表各加入第二个变体摘要，并限定 `sensor` 只能为 1 或 2。 |
| 内核 | `tools/tests/test-camsensor-profile-variants.py` | 白名单数量、四个模块导出摘要、同角色差异字节位置、内核白名单一致性和错误模式拒绝检查。 |
| 用户态 | `userland/build.sh` | 前摄与广角按候选列表选择本机实际拉取的 `_i` 或 `_ii` 模块与配套 tuning，不再写死 `_i` 文件名。 |

## 4. 长焦与超广角模块资料

| 角色 | 候选模块（`odm/lib64/camera`） | 模式数 | 解析要点 |
|---|---|---:|---|
| 长焦 3x | `annibale_ofilm_ov50m_tele3x_i`、`annibale_sunny_ov50m_tele3x_ii` | 12 | 4 lane、C-PHY 非三相（`is3Phase=0`）、CFA=1（BGGR）；分辨率含 8192×6144@12、4096×3072@30、4096×2560@30/60、4096×2304@30/60、1920×1080@120；主流通用 `virtualChannel=[0,1]`、`dataType=43`（RAW10）或 45（14-bit），多数模式另带 `dataType=25` 的伴随流；寄存器为 16 位地址、8 位数据。 |
| 超广角 | `annibale_sunny_ov08f_ultra_i`、`annibale_aac_ov08f_ultra_ii` | 5 | 2 lane、D-PHY、`virtualChannel=[0]`、RAW10；模式 0–3 为 3264×2448@30、3264×1836@30、1632×1224@30、3264×2040@30（CFA=4，RGGB），模式 4 为 1440×1080@10（CFA=1）；寄存器为 8 位地址、8 位数据，含 3000 µs 延时，不在当前导出器允许的延时集合内。 |

现有内核只探测 wide（OVX8000，CCI0 M1）与 front（OV20B40，QUP SE9）。按 `docs/plan/camera-plan.md` 与硬件图谱，长焦挂在 CCI1 M0，CSI PHY 为 CSIPHY1；超广角挂在 QUP SE8 I2C 地址 `0x7a`，CSI PHY 为 CSIPHY2。两者需要各自的上电时序、复位、MCLK、CSI/PHY 配置和用户态虚拟设备注册，不能只靠扩展现有 wide/front profile 白名单完成。

## 5. 本轮验证

| 检查 | 结果 |
|---|---|
| `tools/tests/test-camsensor-profile-variants.py`（使用 `K90_FW_CAMERA_DIR` 指向本地模块） | 4 项全部通过，四个模块导出摘要与预期一致。 |
| `tools/tests/test-camsensor-v5.py` | 4 项全部通过。 |
| `bash -n userland/build.sh` | 语法通过。 |
| 内核/用户态完整构建与真机刷写 | 未执行，需要 macOS + Xcode 构建环境与真机连接。 |

## 6. 未完成与下一步

- 长焦与超广角：扩展 `camsensor_profile.py` 以接受 8 位寄存器地址和 3000 µs 等延时，导出超广角候选 profile；内核增加 OV50M、OV08F 探测与上电、时钟/PHY 选择、profile 校验和用户态相机设备注册。需要真机读取实际 chip ID 判断本机为 `_i` 还是 `_ii`，并逐项验证预览、切换与断电。
- 后摄广角、前摄：本轮变体白名单变更需在 macOS 构建内核与根盘后上机回归；若原机为 `_ii` 变体，预期仅来源哈希不同，仍使用同一套 mode 24、mode 4 管线。
- P33 拔线黑屏与看门狗复位的既有显示修复已在 `main` 的 `440e8caa`，但仍需真机拔线 30 分钟复测，见 Issue #62。
