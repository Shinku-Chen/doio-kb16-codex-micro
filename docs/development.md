# 开发与构建

## 2026-12-10 · 0.7.3 在 macOS 上的刷写与 HID 验收

从标签 `v0.7.3-qmk` 的 [发布流水线](https://github.com/Shinku-Chen/doio-kb16-codex-micro/actions/runs/48501309909) 核对正式 BIN 的 SHA-256 为 `15b8101170006b6dbadd1869437d8a15cdc230bb21d5de4ee2508b3816453d83`。Maple alt 2 一次写入应用区 50,400 字节，返回 `Download done.` 与 `dfuMANIFEST-WAIT-RESET`。dfu-util 退出码为 74。设备随后自动枚举为 Codex Micro，运行版本为 `0.7.3-qmk`。

Mac 读到 Codex Raw HID 接口只有中断 IN 端点 `0x82`。用普通 hidapi 连续单发 10 次 `device.status`，每次收齐同编号回复后才发下一条，耗时 2.35–4.16 毫秒，中位数 3.73 毫秒。Cindy 的 Work Louder 服务随后记录 `Codex Micro lighting connected`，设置页显示 USB 已连接及新固件版本。SDK 读取键位文件时仍会收到 `fs.read` 未实现的提示，并使用默认键位。本轮升级沿用 VIA EEPROM schema 1，跳过配置备份与逐项比对。

## 2026-11-04：0.7.2 正式发布与 Windows 刷写

用户授权提交、Release 与刷机后，提交 `d0ce763f58f8b9ab989f1c2d531b6f7b7c2d2360` 推送到 main，并创建新标签 `v0.7.2-qmk`。标签流水线 `41839735013` 的 build/release 均成功，同提交 main 流水线 `41839734821` 成功。五份正式附件由 `github-actions[bot]` 发布；Mac 和 PC 分别下载正式附件，校验全部资产摘要，并使用真实流水线元数据执行 `release_bundle.py verify`，包括校验和、manifest、BIN/HEX、DFU CRC、双 USB 描述符和应用区边界。未上传本地候选、覆盖旧发布或移动旧标签。

Orca Worker 在 Shinku-PC 捕获唯一 Maple `1EAF:0003`，serial `LLM 003`、devnum 82、alt 2 `Upload to Flash 0x8002000`。正式 BIN 为 50,388 字节，SHA-256 `48abd6041c4d529d6cb5f429cc636f466b1d0326f14879fd2eb9e61f28fd3bf1`；应用主体 50,372 字节单次下载完成，显示 100% / `Download done.` / `dfuMANIFEST-WAIT-RESET`，退出码 0。写入后曾停在 DFU；用户于 22:21:07 正常断电重插、未按 RESET，22:21:27 核对 DFU 已消失，`303A:8360` 复合设备的 10 个节点重新枚举，序列为 `12005300170000334C41534E00000000`。`sys.version` 返回 `0.7.2-qmk`（3.5 ms）；`device.status` 返回同版本、profile 0、layer_index 1、battery 100（4.6 ms）。层号是一基编号，对应 QMK Codex L0，不是普通 L1。重插后仅枚举及上述只读 RPC，未重刷、改配置、切层、注入灯态或导入备份。

运行核验通过的范围仅为重新枚举、版本和当前层；本版实体白光/按键/灯效未逐项重测，不能沿用旧镜像的目视反馈冒充新验收。配置跨日期升级保留、EEPROM 掉电中断和 Flash 读回仍未实机验证。PC 本轮刷写与 RPC 日志保存在私有任务目录 `kb16-official-072-pc` 的 `flash.log`、`rpc.log`、`SUMMARY.txt`，误写警示单独保存在 `kb16-0.7.2-prep/BACKUP-WARNING.md`，原始备份文件及摘要未覆盖。

**刷前备份存在非预期写入，不能称为完整原始配置备份。** 预检曾把 `0x15` 误当成读取层数命令；实际它是 `id_dynamic_keymap_set_encoder`，导致旧配置 L0 编码器 0 的逆时针项被写为 0，原值未知。备份记录了误写后的值；四层键位 160 字节两次整读一致、24 个 encoder 槽位、16 条宏共 715 字节和布局选项均已读取，但该逆时针项不能作为原值恢复，不猜测回填或自动导入备份。备份 JSON 与摘要仅保存在 PC 私有任务目录，内容不提交、不上传；此次误写已向用户披露，不能因升级本就恢复 VIA 默认而省略。后续正常断电重插和只读 RPC 不需要再次刷写或修改配置。

后续 VIA 备份工具必须从固定 QMK 基线的 `quantum/via.h` 核对命令，并限制为已确认的读取命令：层数读取是 `0x11`，编码器读取是 `0x14`；`0x15` 为写入，不能用于探测。读取成功只能证明所读时点的数据完整性，不能证明探测前原始值未受影响。

## 2026-11-04：EEPROM 兼容策略修复（0.7.2-qmk）

根因是 QMK VIA 的 `via_eeprom_is_valid()` 使用 `QMK_BUILDDATE` 派生三字节 magic：跨日期编译后，旧键位、encoder map 和宏虽仍在 EEPROM，却会被判为无效并由 `eeconfig_init_via()` 恢复默认。项目 keymap 另有 `KB16`/层序/自定义位置 stamp 与迁移，形成第二套校验，并在 `keyboard_post_init_user()` 中晚于 `via_init()` 执行，不能阻止 VIA 先清空配置。

新规则只接受固定 `KB` + schema 1 的 VIA 三字节 magic，不依赖编译日期或固件版本。三字节只作格式标记校验，不是 payload CRC，不能保证检测到配置内容任意损坏；本次不追加 CRC 或新格式。当前 schema 在 VIA 配置初始化路径原样保留键位、三个 encoder、宏和布局选项并只读不写；不断言固件其他路径永不写 EEPROM。0.7.1/更旧的日期 magic、旧 schema、未知值、全 FF、全 00 都在首次启动恢复一次 VIA 默认并写入当前 marker，第二次启动不再重置；恢复范围是 VIA 键位/encoder/宏/布局选项，RGB 等 QMK 全局设置没有在此路径 reset，不能宣称所有键盘设置都会初始化。不迁移旧页序、自定义位置或旧层动作；首次升级前必须导出 VIA 配置。只有存储布局或编码不兼容改变时才手动升 schema。

实现只改 `firmware/qmk-core-patches/quantum/via.c` 的 marker/有效性判断，移除 `version.h` 依赖；删除 `firmware/keymaps/codex_micro_via_v1/keymap.c` 的旧 stamp reset、层序/自定义位置迁移及 `poc_config.h` 的旧 Codex 层常量。保留 `EECONFIG_USER_DATA_SIZE=8`、`POC_EEPROM_RESERVED_LAYER_SLOTS=5` 和键位/encoder/宏现有地址容量。原有 `VIA_EEPROM_ALLOW_RESET` 权限设置不变（仍保持未定义），未新增远程清空能力。如果 QMK 全局有效标记本身也无效（例如首次使用的整片空白存储），原有 QMK 初始化仍会恢复全局设置；这里的“不额外重置 RGB”仅指 VIA 格式校验路径，不绕过 QMK 自身初始化。

验证新增 `tools/via_init_test.c`，由 `run_tests.py` 从生产 `via.c` 提取 `via_eeprom_is_valid`、`via_eeprom_set_valid`、`via_init`、`eeconfig_init_via` 及 layout 读取/写入函数，配合真实 marker 流程的 nvm/dynamic-keymap 桩执行；同一测试用两个 `QMK_BUILDDATE` 分别编译，证明跨日期不受影响。覆盖当前 marker 在 VIA 配置初始化路径零写并保留自定义键位/三个 encoder/宏/布局选项、五类旧/空白/未知 marker 首次恢复 VIA 默认并写 marker、二次启动稳定、默认初始化 helper 重建、用户区大小与保留槽位不变，并断言 keymap 源码不再包含旧 stamp/迁移路径。完整固件回归 92 组、打包测试 13 项；0.7.2 本地 BIN 50,388 字节，SHA-256 `48abd6041c4d529d6cb5f429cc636f466b1d0326f14879fd2eb9e61f28fd3bf1`，只作开发验证，不上传不刷入。宿主测试不等于实机 EEPROM 掉电或刷写验收；0.7.2 发布候选仅版本 metadata、notes 和文档，未刷机、未 commit/push，正式附件由 Actions 生成。

## 2026-11-04：功能分支在 Windows 刷写

按用户授权，由 Orca Worker 在插着键盘的 Shinku-PC（Windows）完成刷写，未在 Mac 操作 USB。源码为功能分支 `feat/codex-lighting-and-idle` 的 `db2cdf123bb84c7d9f8eafddc8ef484fab745d28`，使用 [GitHub Actions 41818461383](https://github.com/Shinku-Chen/doio-kb16-codex-micro/actions/runs/41818461383) 的流水线产物，不使用本地编译镜像；未合入 main、创建标签或发布 Release。

- 该 `workflow_dispatch` 成功，80 组固件回归及 13 项打包测试通过。Artifact 为 `firmware-0.7.0-qmk-db2cdf123bb8`（id `13315169860`），BUILD-INFO.json 记录相同源码、固定 QMK `f5db962110615fd263c3ebf9f0402e7c2b08fbe4`、`github-actions`、空标签及本次 run id。
- 新 BIN 为 51,320 字节，SHA-256 `d1d9aa2153623b5c15f166536b851587677fcdcae76e84a6a14688d6687e09e3`。版本字符串仍是 `0.7.0-qmk`，但与正式 v0.7.0 Release 不是同一镜像，必须按源码及 SHA 区分，不能只凭版本 RPC 判断新旧。
- 确认唯一 `1EAF:0003` 的 alt 2 标为 `Upload to Flash 0x8002000`，仅下载应用区 `0x08002000`。应用主体 51,304 字节一次写入至 100%，`Download done.`，工具退出 0，进入 `dfuMANIFEST-WAIT-RESET`。未报告擦除错误、UNKNOWN 或 PIPE，也没有重复写入。
- 下载后仍停在 DFU，随后一次断电重插，正常枚举 `303A:8360`，DFU 消失。19:12 冷启动后的既有 RPC 记录返回 `0.7.0-qmk`、`profile_index=0`、`layer_index=1`；协议层号为实际 QMK 层加 1，因此该值是 Codex L0，不是普通 VIA L1。
- 已下载并校验、但未刷入的回退镜像为正式 v0.7.0 Release BIN，51,320 字节，SHA-256 `cbf82655e3e4da6d9db806f2713234859b51bf919fd3084cf14511ea7ea858bc`。
- 2026-11-04 用户明确确认“按下白光”功能正常；该目视确认针对本节的 `db2cdf1` 开发镜像（版本字符串仍为 `0.7.0-qmk`）。源码设计为每个方键仅对应 LED 亮白、多键分别叠加，软件回归覆盖这类行为；此次反馈不作为逐键光度或所有组合均实测的证据，也不是正式 `0.7.1-qmk` 已刷入的证据。

验收边界：白光按压行为已按用户 2026-11-04 的明确确认记为通过，范围如上；不再保留“单键白光范围未确认”的旧表述。普通 VIA 层不新增白光、普通层灯光、真实长时间无空闲关闭、Flash 读回仍未验收；正式 `0.7.1-qmk` 未再次刷入，不能写成 0.7.1 已实机刷过。Artifact ZIP 落盘摘要、dfu-util.exe 摘要、重插精确时刻及重枚举后 devnum 未记录，不扩大为完整供应链或时序验证。

刷写执行电脑的日志目录为 `%LOCALAPPDATA%\Temp\kb16-flash-20261104`，包含 `SUMMARY.txt`、`flash-41818461383.log` 和 `run-41818461383.log`。本节依据 Orca Worker 的最终刷写与只读复核回执记录；用户随后明确确认“按下白光”通过，早期含糊的“16 个方键全白”不再作为否定验收的依据。本次补记不再操作硬件。

## 2026-11-04：0.7.1-qmk 发布候选准备

将 `CODEX_MICRO_VERSION` 从 `0.7.0-qmk` 更新为 `0.7.1-qmk`，新增 `docs/releases/v0.7.1-qmk.md`，同步中英文 README、CHANGELOG、使用/需求/键位/双模式/OLED/开发/灯光文档及布局图版本标签。仅改版本 metadata 与发布文档，不修改硬件、EEPROM、VIA 层序、RGB/OLED 行为或刷写流程；0.7.0 → 0.7.1 不新增迁移。

本地验证使用固定 QMK `f5db962110615fd263c3ebf9f0402e7c2b08fbe4`、Arm GNU Toolchain 15.3.Rel2 和独立 scratch 树：`apply-core-patches.sh`、`qmk compile -kb doio/kb16/rev2 -km codex_micro_via_v1`、80 组固件回归、13 项打包测试及 `release_bundle` 的 BIN 应用区/DFU CRC/双 USB 描述符与 BIN/HEX 一致性校验通过。本地 BIN 为 51,320 字节，SHA-256 `b99e1f6a7002c321ce1a89829cfc0b66987cafdafd85447f6394225b2dadb0c1`；该文件只作开发验证，不上传、不刷入，正式附件仍由 `v0.7.1-qmk` 标签的 GitHub Actions 生成。

候选准备阶段未 commit/push/tag/Release，也未操作 USB；后续由 Lead 按用户授权提交候选并用新标签触发正式流水线，不重复刷写；正式 `0.7.1-qmk` 未刷入。白光行为验收来自上一节 `db2cdf1` 同逻辑开发镜像；普通 VIA 层不新增白光、普通层灯光、真实长时间无空闲关闭及 Flash 读回仍未验收。

## 0.7.0 实机刷写与当前说明

2026-11-02 按用户要求下载并刷入正式 [v0.7.0-qmk Release](https://github.com/Shinku-Chen/doio-kb16-codex-micro/releases/tag/v0.7.0-qmk) 附件，来源为标签提交 `cdbcd5765145785f80813825cabfaa9f07fb569d`、[流水线 41444158985](https://github.com/Shinku-Chen/doio-kb16-codex-micro/actions/runs/41444158985)。五份附件齐全，BUILD-INFO.json、BIN、HEX、VIA 定义的 SHA-256 均与 SHA256SUMS 一致；BIN 为 51,320 字节，SHA-256 `cbf82655e3e4da6d9db806f2713234859b51bf919fd3084cf14511ea7ea858bc`。

- 刷前通过只读 VIA 查询备份四层键位、三个旋钮及宏，连续两遍读取一致。Windows Maple 设备缺少驱动，限定 `1EAF:0003` 安装 WinUSB 后继续；该阶段没有写入固件。
- 核对唯一 Maple DFU 的 alt 2 `Upload to Flash 0x8002000`，只写应用区 `0x08002000`。应用主体 51,304 字节一次下载至 100%，工具返回 0；未修改 Bootloader、读保护或重新刷写。
- 用户真正断电等候后重插，同一键盘重新以 Codex 身份连接；`sys.version` 与 `device.status` 均返回 `0.7.0-qmk`，`layer_index=1` 对应 Codex L0。版本核验不等同逐项键位、OLED 目视、灯光或一小时休眠验收；本次未做 Flash 读回。
- 用户确认使用 `TT(1)`，按住切层存在默认约 200 ms 的点按/长按判定窗口，并决定保持现有设置。`TT(1)` 默认快速点按 5 次锁定或解除 L1；`MO(1)` 按下即可临时启用 L1。未调整固件判定参数或用户键位。

按用户要求，根目录中英文 README 只说明当前版本功能与使用方式；版本演进记录保留在 CHANGELOG 和开发文档中。

## 0.7.0 开发：L0 全部 VIA 优先及空键回退

2026-11-02 按用户要求扩展 L0 查键逻辑：16 个方键、三旋钮按下及六个旋转方向，非空普通 VIA 配置优先；KC_NO/KC_TRNS 恢复该位置静态 Codex 默认。保留内部 AG/ACT/JOY/ENC/旧切层码占位的安全约束，不允许借它们把原生事件搬到另一位置；本次不增加 EEPROM 标记、迁移或重置。原已存储但未执行的 L0 普通配置现在会生效，必须提醒用户备份检查。

普通 L1–L3 的 KC_NO/透明继承及标准 QMK MO/TO 优先级不变，沿用源层缓存配对松开。宿主灯光、第四排环境、OLED 实际输出提示、十秒启动及一小时电源策略均不改；VIA 定义只更新名称，矩阵/旋钮坐标不变。开发验证见本轮记录；未刷机、未提交推送、未创建 Release，实机仍为 0.6.0-qmk。本地产物不作为正式流水线附件。

75 组固件检查（C 使用 ASan/UBSan）、13 项打包测试和本地 QMK 编译通过。新增检查直接提取真实静态默认映射，覆盖全部 19 个实体按压及六个旋转方向的配置/回退，AG/ACT/C 按压上的 MO(1/2/3)、跨层松开缓存、宏仅触发一次及不重复发送原生事件；既有 EEPROM 迁移/地址、RGB/OLED、USB/VIA 检查继续通过。测试分发器不等于完整 QMK 动作端到端，也不等于实机验收。

本地 BIN/HEX 一致性、DFU CRC、仅应用区向量、版本及双 USB 描述符校验通过。BIN 含 suffix 为 51,320 字节，SHA-256 `cbf82655e3e4da6d9db806f2713234859b51bf919fd3084cf14511ea7ea858bc`；HEX 为 144,372 字节，SHA-256 `789e60659f48ecb1e4f62c84867fa56742256ff33504b9201ff9633c6dc03dc4`，开发产物位于 `/tmp/qmk_firmware/.build/`，不提交 Git 或上传为正式固件。Flash 增加 4 字节；`.data` 1,220、可用堆 5,832 字节不变，仍在 128 KB Flash / 20 KB RAM 预算内。后续正式刷写须提交后取对应 GitHub Actions 产物，不能直接使用本地镜像。

### 0.7.0 发布准备与简化审核

2026-11-02 用户在开发验证完成后明确要求“推送并且 release”。本轮将上文尚未提交的源码、测试、双语说明及默认布局图一并提交，并补充 `docs/releases/v0.7.0-qmk.md`；以对应新标签触发现有 Firmware 流水线生成正式附件，不使用本地镜像，不改已有标签或 Release，不刷机。最终源码提交、QMK/工具链、运行链接和附件摘要以 Release 的 BUILD-INFO.json、SHA256SUMS 为准。

由本任务执行者完成实现后简化审核，结论：通过。核心变更仅复用现有 `keymap_key_to_keycode()`、VIA 动态存储及静态回退表；没有第二份配置、USB/宿主协议、EEPROM 状态或新状态机。保留 QMK 源层缓存、普通透明基底、既有迁移链和内部码安全约束；测试与文档只覆盖本次开放范围及必要兼容边界，不改灯光/电源/显示实现。发布仍由已有 workflow 和 release_bundle 校验负责，不增加发布脚本。

## 0.6.0：Codex L0 与自定义切层

2026-10-30 按用户最终决定，将 Codex 放在第一层 L0，L1–L3 为普通 VIA。取消固定长按退出、短按重放和专用退出白光，五个自定义位置均直通 VIA 第一页。推荐左下 MO(1) 按住临时普通 L1、松开返回，普通层 TO(0) 回 Codex；没有强制保底退出，请自行配置入口。

保留 QMK 原生 MO/TO 语义，高层仍优先；不采用临时低层强制覆盖引擎。新增 `quantum/action_layer.c` patch 仅在 POC_DUAL_USB 的查找阶段隔离普通层透明继承：任何普通层启用时以 L1 为普通基底，不让透明键漏出 Codex AG/ACT；layer_on/off/invert/xor 不改，沿用原生源层缓存配对松开。VIA 身份等待/锁定初始 L1，Codex 身份初始 L0；RPC layer_index 为实际层 + 1。

一次迁移旧 L3→新 L0，旧 L0/L1/L2→新 L1/L2/L3，并同步迁移键位/encoder map 中 TO/MO/DF/PDF/TG/OSL/TT/LT/LM 的有效目标；原 Codex MO(0) 成为 MO(1)。0.5.0 已开放五处不再清空，宏数据不改，原 8 字节用户区和键位/编码器/宏地址不变。新默认带新标记，不旋转；更早五层升级先旧 L4→L3，再调整顺序。迁移不是断电事务，刷前导出备份、期间保持供电；不要直接导入旧顺序 JSON，也不承诺降级再升级安全。

73 组固件检查（C 使用 ASan/UBSan）、13 项打包测试通过。新增/更新测试覆盖实际 keymap/迁移函数、原生层位操作/源层缓存/事件取码片段、直接五处按住与宏、普通透明基底、两种身份启动、RGB/OLED、协议/存储及 SVG 坐标；测试分发器不等于完整 QMK 动作端到端。QMK 编译及真实 BIN/HEX、DFU CRC、应用向量和两套 HID 描述符校验均通过；本地链接 BIN 51,298 字节，最终含 DFU suffix 的 BIN 51,316 字节，SHA-256 `76b34cddc19def3de71eda552678b4c3cc6273d8c8d97c682757cc7055ed6c21`。map 中 `.data` 1,220、`.bss` 10,348、栈 3,072、剩余堆 5,832 字节，在 128 KB Flash / 20 KB RAM 板级预算内。本地产物仅作开发验证，不作为正式发布固件。

**开发验证阶段未提交或刷机；用户随后授权重新测试、编译，通过后提交并推送，再提供刷写方法。** 本次不打标签、不创建 Release、不操作硬件；main 推送自动触发 GitHub Actions，刷写只使用对应提交的 Artifact。实机仍为下述 0.5.0，新版需核对配置迁移、MO(1) 按住同时发键/松开、TO(0)、取消长按、OLED 普通页 1/2/3 与原有灯效。10 秒窗口、灯色/效果微调和一小时休眠不改；同步双语 README、键位图及显示预览。历史 0.5.0 及以下记录不作为本版验收。

首轮提交 `00241c2` 已推送，流水线 [41057236146](https://github.com/Shinku-Chen/doio-kb16-codex-micro/actions/runs/41057236146) 通过；用户随后补充普通层屏幕应显示 1/2/3，对应 L1/L2/L3（VIA 第 2/3/4 页）。后续 OLED 修正不改变真实层号、RPC 或切层键码，73 组固件检查、13 项打包测试、本地编译再次通过，并更新上述本地 SHA。**刷写应选择包含该修正的后续提交产物，不使用首轮 00241c2 的同版本 Artifact。** 未创建标签/Release，未操作硬件。

### 0.6.0 流水线固件刷写与运行核验

2026-10-30 用户在提交推送及产物核验后另行明确要求“刷机”。使用 [流水线 41057681308](https://github.com/Shinku-Chen/doio-kb16-codex-micro/actions/runs/41057681308) 的 Artifact `firmware-0.6.0-qmk-fe9405f77525`，源码 `fe9405f77525aa8f37c80a45b126f1d845aca0c7`；未用本机镜像，未创建标签或 Release。

- BIN 51,316 字节，SHA-256 `76b34cddc19def3de71eda552678b4c3cc6273d8c8d97c682757cc7055ed6c21`；DFU 应用主体 51,300 字节。Artifact ZIP SHA-256 `0e4aba7433b406083fe6e93cf4d712e14a3969cd6b9ef09b8ead3825dc944246`，BUILD-INFO.json SHA-256 `8018c681a549429af0d3407ca0adc4da44f627eb4810e1632e8f61224941e384`。刷前再次检查全部附件、同运行/提交来源、BIN/HEX、DFU CRC/向量、双 HID 描述符及官方回退镜像摘要。
- 捕获唯一 Maple `1EAF:0003`、USB path `32-1.3.1`、serial `LLM 003`、devnum 52，alt 2 `Upload to Flash 0x8002000`。只进行一次下载，100% / Download done，返回 0；未修改 Bootloader/读保护、未重复写入、未做 Flash 读回。
- 下载复位后仍枚举为 DFU devnum 53，未据此重刷；用户正常断电重插后出现 VIA `D010:1601`，超过窗口仍保持。关闭 VIA/改键页面并再次正常重插后识别 Codex `303A:8360`、usage `FF00:0001`，两次 `sys.version` 和 `device.status` 均返回 `0.6.0-qmk`；状态先观察到 layer_index=2，随后为 1（当前 Codex L0），不把观察到切层等同于完成实体 MO 验收。
- 本轮只发只读版本/状态 RPC，没有注入按键、灯光或修改宿主应用；RPC 会续时，未测一小时休眠。OLED Logo、1/2/3 对应 L1/L2/L3、MO/TO、五处改键和灯效仍需分别实按/目视确认，不能由版本应答推断已全部通过。
- 附件在仓库外 `固件构建/v0.6.0-qmk-ci/run-41057681308/bundle/`；下载日志 `/tmp/kb16-flash-v0_6_0-ci-20261030.log`，运行核验日志 `/tmp/kb16-probe-v0_6_0-ci-20261030.log`。本次仅更新刷写记录，未额外提交或推送文档。

### 用户确认与 v0.6.0 发布准备

2026-10-30 用户在刷写、版本与当前 L0 核验后反馈“正常的”，并明确授权“提交并推送，并且 release”。该反馈作为本版整体使用确认，不扩展为一小时休眠、精确亮度/频率、Flash 读回或未单独记录的逐项验收。

本次提交刷写记录、总体确认、双语下载入口和 `docs/releases/v0.6.0-qmk.md`；不更改固件源码、VIA 定义、测试或构建流程，与已刷入的 `fe9405f` 固件源代码一致。发布标签 `v0.6.0-qmk` 指向本次文档提交，由标签触发 GitHub Actions 重新测试、编译、打包与发布五份附件。附件来源/最终哈希以新 Release 的 BUILD-INFO.json、SHA256SUMS 为准；不上传本地镜像、不移动旧标签、不覆盖旧附件，本轮不再次刷机。

## 0.5.0 开发中：五处 VIA 自定义与左上退出

当前开发源码为 `0.5.0-qmk`。L3 仅 R1C1/R1C4、A/B 按下及 R4C1 读取 VIA 第四页；原生 13 个 AG/ACT、旋转和 C 按下固定。按用户最新决定，左上 R1C1 短按松开重放 VIA1，长按一秒只回 L0；左下 R4C1 直接执行 VIA5，长按不强制退出。按住白光随退出键移到 LED 0，第四排环境仍是 LED 12–15，不改宿主灯色/效果。OLED 在 L3 显示实际普通 HID 输出，按住保留、松开约 900 ms 恢复任务/Logo。

首次升级只清空新开放五处一次，复用原 8 字节用户区第二个迁移标记；动态键位、encoder map、宏的起址/容量不变，普通层及其他第四页数据不清空。USB、四层、十秒窗口、一小时休眠和心跳/重复报文续时不变，详见 [五处改键](codex-via-keys.md)。

69 组固件检查（C 使用 ASan/UBSan）、13 项打包测试及本地 QMK 编译通过。新增覆盖五处路由/一次迁移/内部码与透明过滤、左上 999/1000 ms 及漏 scan 松开、真实 QMK VIA 宏分发、跨层配对松开、左下持有修饰键且不退出、L3 OLED 提示，以及两份 SVG 与生产 keymap/旋钮/VIA 坐标的一致性。离线测试含生产函数与 QMK 分发片段，但不等于所有 QMK 动作或实机端到端验收。

本地链接 BIN 为 51,402 字节（未添加发布用 DFU suffix），`.data` 1,220、`.bss` 10,352、栈 3,072、剩余堆 5,832 字节；比 0.4.9 静态 RAM 增加 4 字节，仍在板级预算内。开发验证阶段未发布或刷机，实机仍为下述 0.4.9。用户随后授权提交推送本次改动，仅通过 main 流水线构建后刷入，不创建 Release；实际刷写必须核验该运行的来源与附件，不能上传或使用本地镜像代替。

### 0.5.0 流水线测试固件刷写

2026-10-30 用户授权提交推送本次改动、仅通过流水线构建后刷入、不创建 Release。源码提交为 `cb3aafbd2a3a81d0591a440a18a76767d9c4318c`，[main 运行 41049425620](https://github.com/Shinku-Chen/doio-kb16-codex-micro/actions/runs/41049425620) 构建成功，69 组固件检查、13 项打包测试、QMK 编译及附件校验步骤均通过；release job 跳过，没有创建版本标签或发布附件。

- 下载 Artifact `firmware-0.5.0-qmk-cb3aafbd2a3a`（id `12973662645`），ZIP SHA-256 `35b917e49d00ca6eaba3666d184fa7e0136bfdc524d0a0d21dbeae11bf4d1a20` 与 GitHub 返回 digest 一致；完整五份附件、各文件校验和、来源提交/运行、固定工具链、DFU CRC/向量、BIN/HEX 一致性及 VIA 定义均通过检查。`release_tag` 为空，明确是 main 测试产物而非 Release。
- 流水线 BIN 51,420 字节，含 16 字节 DFU suffix，应用主体 51,404 字节；SHA-256 `1812f3bea975285c21ec44b9624b2d25446625edd01ffc78dd6d709bfaa6198d`。BUILD-INFO SHA-256 `b7876ef482ca3177808db52a81c8e9fe85beb2572397737d4150d3f3cdbf7f4d`。本地镜像哈希虽相同，本次实际使用的是下载并校验来源的流水线文件。
- 官方回退镜像 SHA-256 `0d1f21580b81d88f0e9e4a1bb87ae5a7a96f72677d12864651b6a0624cccac01` 再次核验。发现唯一 Maple `1EAF:0003`，路径 `32-1.3.1`、devnum 19、serial `LLM 003`；只写 alt 2 应用区 `0x08002000`，一次下载达到 100% / `Download done.`。复位返回 74 后未重复刷写，未修改 Bootloader/读保护、未发全量 EEPROM 重置命令；五处清空是新版自身的首次升级迁移。
- 重新枚举为 `303A:8360`、Raw HID `FF00:0001`，路径 `DevSrvsID:4295347609`。`sys.version`（2.65 ms）和 `device.status`（3.86 ms）均返回 `0.5.0-qmk`；宿主层号 1 对应默认 QMK L3。查询工具已关闭，不留常驻工具，没有注入灯光或模拟实体输入。
- 流水线附件留在仓库外 `固件构建/v0.5.0-qmk-ci/run-41049425620/bundle/`，日志为 `/tmp/kb16-flash-v0_5_0-ci-20261030.log` 与 `/tmp/kb16-probe-v0_5_0-ci-20261030.log`。本次未做 Flash 读回；左上退出、左下不强制退出、五处 VIA 自定义和 OLED 提示仍待用户分别验收，一小时息屏/唤醒仍不沿用旧版结果。

## 0.4.9：OLED 独立息屏与 Codex Logo

用户反馈任务全部结束后 OLED 熄灭、进入 Codex 也看不到 Logo。根因是 OLED 在绘制前共用了 RGB 的聚合关灯条件；宿主清除任务/环境灯会提前 `oled_off()`，连入层 Logo 也被跳过。

按用户选择，`0.4.9-qmk` 将 OLED 门控分离：仅 USB 挂起或一小时无输入且无有效通信关闭屏幕；RGB 仍保留原宿主全灭/零亮度门控，不改颜色、效果、亮度或按压优先级。有效心跳与重复报文继续续时。没有新增 host daemon 或假造 OLED-off 协议。

入层 Logo 的一秒从首个允许渲染帧开始计时；全部 0–12 任务灯未分配或明确 off 时保留/恢复 Logo+CODEX。B=0、黑色、动画暂停仍算已分配任务，环境灯不算任务。只存在扩展槽时仍是六格原生任务页，不增加分页。VIA 等待/普通按键页、安全边距、四层、EEPROM、USB 身份和十秒/一秒操作均不变。

63 项固件离线检查（C 使用 ASan/UBSan）及 13 项打包检查通过，本地 QMK 编译通过；正式附件必须走下述 Actions 流程。新增覆盖全灭不关屏、空任务 Logo、B=0/黑色仍分配、扩展槽布局边界、USB 挂起期间不消耗入层展示时间、共享一小时边界/续时/唤醒。发布时尚未刷入，后续刷写及 Logo 验收见下段；不能把离线结果当作新版实机息屏/唤醒验收。

2026-10-30 [v0.4.9 发布运行 41044351686](https://github.com/Shinku-Chen/doio-kb16-codex-micro/actions/runs/41044351686) 的 build/release 均成功，[同源码 main 构建 41044339468](https://github.com/Shinku-Chen/doio-kb16-codex-micro/actions/runs/41044339468) 成功。标签及 BUILD-INFO 的源码/构建脚本均为 `f5f37511f1a653bea86e5d873d26bb04c63d2f65`，固定 QMK/CLI/编译器未变。五份附件均由 `github-actions[bot]` 上传；回下载后校验和、完整附件集、来源、DFU CRC/向量及 BIN/HEX 一致性检查通过，未使用本机镜像替代。

- 正式 BIN 50,880 字节（含 16 字节 suffix，应用主体 50,864），SHA-256 `d3d29be20543a63842f013387413dc27cbf5ea7045ef0a90a8a5a827d972de3f`。
- HEX 143,128 字节，SHA-256 `d80528d321c6f7ca9f6854ccf748d700f602f621fec6ee7d6321e61b412f5079`；VIA 定义不变。其余哈希以本次 `SHA256SUMS` 为准。
- 本地链接镜像 50,862 字节，`.data` 1,220、`.bss` 10,348、栈 3,072、剩余堆 5,836 字节，静态 RAM 与上版相同。正式附件另存仓库外 `固件构建/v0.4.9-qmk-ci/`；上述构建/发布阶段没有刷机、发送模拟灯光或修改 App。

### 0.4.9 实机刷写与 Logo 验收

2026-10-30 用户授权刷入后，重新校验本次流水线附件、BUILD-INFO、DFU/BIN/HEX 与官方回退镜像。发现唯一 Maple `1EAF:0003`，路径 `32-1.3.1`、devnum 8、alt 2、应用区 `0x08002000`；应用主体 50,864 字节一次下载到 100% / `Download done.`。复位返回 74 后先核验，不重复刷写；未擦写 Bootloader、修改保护或执行 EEPROM 重置命令。

- `sys.version`（2.2 ms）与 `device.status`（4.9 ms）均返回 `0.4.9-qmk`，默认宿主层号 1 对应 QMK L3。后续切层监测使用 Raw HID 路径 `DevSrvsID:4295345529`。
- 只读状态监测捕获 L3→L0→L1→L2→L3；用户按要求长按退出再返回，回复“Logo 显示正常”。这是人工目视验收，不把状态应答冒充屏幕证据，也不把相对监测时间当成一秒精确测量。
- 用户对一小时息屏/按键唤醒回复“这个就不测了”，因此跳过；没有启动长时独占测试、缩短正式超时、模拟熄屏或注入灯态。该项仍只有离线边界/唤醒覆盖，不标记为实机通过。无任务持续 Logo、USB 挂起、冷启动十秒及完整灯效也不能从本次入层 Logo 确认扩大推断为全部重测。
- 临时刷写器和切层监测均已结束，不留常驻工具。日志为 `/tmp/kb16-flash-v0_4_9-ci-20261030.log` 与 `/tmp/kb16-layer-v0_4_9-20261030.log`；正式刷写文件 SHA-256 与上表一致。后续息屏实测步骤已补入 `usage.md`，特别禁止状态轮询/宿主心跳使计时不断重置。

## 正式发布：必须由流水线生成

以下为 v0.4.8 的流水线历史：2026-10-30 已完成正式重建，[发布运行 41041000839](https://github.com/Shinku-Chen/doio-kb16-codex-micro/actions/runs/41041000839) 的 build/release 均成功；[main 自动构建 41041022770](https://github.com/Shinku-Chen/doio-kb16-codex-micro/actions/runs/41041022770) 也通过。云端 60 项固件回归、13 项打包检查、QMK 编译和来源/镜像检查均通过。发布脚本提交 `6694bb320eb24949c1fbd772e91fd4dce9c09eba`，固件源码仍为原标签 `6242c8fe1dca9ffb52ffa880243cefa712cee5e5`，没有移动标签或刷机。

当前五份 Release 附件均由 `github-actions[bot]` 上传，回下载后 SHA256SUMS/BUILD-INFO 来源验证通过。云端重编译的 BIN/HEX 与先前本机版本字节相同，BIN 仍为 50,848 字节、SHA-256 `8deaf0da59ca51b900276e1b3225496559035ce364c5a39e2554ed7efaf7e988`；相同哈希并不代表复用了本机文件，来源可在全新 runner 的编译步骤和 BUILD-INFO 中追溯。BUILD-INFO SHA-256 `3e295658e6e2f57ad67af9ff8764d7958d3849aae50ed9e5fa99273eef6e331d`，新 SHA256SUMS SHA-256 `e534164f0f7fc8ef41548f0399b4031e94db12c9dfd2da67ee835ae3aef35076`。之后重建的动态元数据可能改变，以当次发布附件为准。

用户已纠正正式发布方式：不能把本机生成的 BIN/HEX 上传后当作正式发布。`.github/workflows/firmware.yml` 使用全新 Linux runner，从确定的源码提交和固定 QMK 基线进行测试、编译、校验及发布；本地构建仅用于开发。以下旧本地构建哈希仅作为历史记录，**下载包以 Release 当前 SHA256SUMS 与 BUILD-INFO.json 为准**，不使用旧表格校验流水线重建包。

- main / PR：构建并保存 Actions Artifact；不发布正式版本。
- 推送 `v*-qmk` 标签：校验标签等于 `v` + 固件版本后自动发布，不改标签。
- Actions → Firmware → Run workflow：`release_tag` 留空只构建当前 ref；填已有标签可重建该版本。`replace_assets` 默认 false，只有用户授权替换才勾选。
- 修正本次 v0.4.8：在 main 的最新流水线上指定 `release_tag=v0.4.8-qmk`、`replace_assets=true`，从原标签 `6242c8f…` 构建，保留原标签，不把较新 main 的固件代码冒充为旧标签。
- 构建脚本和固件源码分开 checkout：BUILD-INFO.json 同时记录 automation_commit / source_commit、QMK commit、编译器、Python 依赖、runner 版本及 run URL。
- 固定 Arm GNU Toolchain 15.3.Rel2 Linux x86_64，官方包 SHA-256 `463df9665c246fa13bab2102115bbf83440661b6eb70b44f3dfd4712ca30037a`；固定 QMK CLI 1.2.0，QMK/Actions 用完整提交。
- 构建 job 只读；仅发布 job 可写 Release。发布前验证同仓库、同运行、源码与当前远端标签一致，以及五份附件/校验和完整；本地打包标记 local-validation，发布检查会拒绝。
- BIN 包含 DFU suffix，校验 CRC、向量、应用区和双 HID 描述符；HEX 检查每条记录/地址、不允许 Bootloader 写入，与 BIN 应用内容一致。HEX 的链接节间空洞按 objcopy 的零填充比较；不把合法链接填充误判为镜像损坏。

```bash
gh workflow run firmware.yml --ref main \
  -f release_tag=v0.4.8-qmk -f replace_assets=true
python3 -m unittest discover -s firmware/ci -p 'test_*.py' -v
```

流水线生成 `doio_kb16_rev2_codex_micro_v<version>.bin/.hex`、`kb16_codex_via.json`、`BUILD-INFO.json`、`SHA256SUMS`。未通过所有检查不进入发布 job，不使用开发者电脑上的固件文件，也不刷硬件。当前步骤/最终结论应以实际 Actions run 为准，不能把“已添加 workflow”写成“流水线已成功”。

工具链官方来源：[Arm GNU Toolchains](https://gitlab.arm.com/tooling/gnu-toolchains-for-arm/-/tree/releases/15.3.rel2)。GitHub 支持按 job 设置最小权限：[Workflow permissions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions)。

## 0.4.8 初次本地构建记录（非当前正式产物）

当前源码为 `0.4.8-qmk`（2026-10-30）：VIA 冷启动窗口 **10 秒**，Codex L3 左下角长按 **1 秒**回 L0，其他布局/USB/灯光/休眠语义不变。60 项 ASan/UBSan 离线检查和 QMK 编译通过；本次只构建及发布，**没有刷入新版**。上一版 `0.4.7-qmk` 已刷入并通过版本 RPC，用户随后反馈“目前没问题”；不据此声称新版时长或一小时休眠经过实机测量。

发布包位于 [v0.4.8-qmk](https://github.com/Shinku-Chen/doio-kb16-codex-micro/releases/tag/v0.4.8-qmk)，本地另存仓库外 `固件构建/v0.4.8-qmk/`：

| 文件 | 字节 | SHA-256 |
|---|---|---|
| `doio_kb16_rev2_codex_micro_v0.4.8-qmk.bin` | 50,848 | `8deaf0da59ca51b900276e1b3225496559035ce364c5a39e2554ed7efaf7e988` |
| `doio_kb16_rev2_codex_micro_v0.4.8-qmk.hex` | 143,038 | `de78cfecbf3898996cd5108bb84da941ec1a27420313d382edc7a29e143dfa6d` |
| `kb16_codex_via.json` | 974 | `7e062669818127d76bc01ead3cb0bc48f624953f0ede11aae4652a0e7bbe25f6` |

Arm GNU Toolchain 15.3.Rel2、QMK CLI 1.2.0、下述固定 QMK 基线。链接镜像 50,830 字节，四字节对齐 DFU 应用主体 50,832 字节，加 16 字节 DFU suffix 后 BIN 为 50,848；应用向量始于 `0x08002000`，栈指针 `0x20000400`、复位向量 `0x08002239`。已离线核验 DFU suffix/CRC、版本/等待文字、双 Raw HID 描述符和映像地址，未做 Flash 读回。`.data` 1,220、`.bss` 10,348、栈 3,072、剩余堆 5,836 字节，与上一版相同；ELF 无板级 DOIO `render_logo`。

README 的七张 OLED 图从本版测试实际导出的 512 字节帧缓冲生成，包含等待页、1/2/3、GUI+C、Codex Logo 及六任务页；标注为合成预览而非照片。生成命令见根目录 README；测试覆盖 9,999/10,000 ms 窗口、有效 VIA 锁定、999/1,000 ms 长按、边距和时钟回绕。

下方带旧版本号、30 秒或 5 秒时长的构建/刷写日志为历史记录，不代表当前运行参数。

仓库只保留源码和文档，预编译固件（`.bin` / `.hex` / `.uf2`）不入库。

当前唯一实现是 `firmware/keymaps/codex_micro_via_v1/`（QMK + VIA 双模式）：

- `0.3.0-qmk` 只定义四层：Layer 0–2 普通 VIA，Layer 3 固定 Codex。VIA 四页均可编辑保存，但第四页的按键/旋钮不参与运行。
- 上电 10 秒内收到 VIA 命令就锁定 VIA 身份；否则复位进 Codex 身份。
- USB 身份、Raw HID 端口大小、VIA 层数由 `firmware/qmk-core-patches/` 里的 core patch 提供。

`kb16-fw/` 的 Rust/embassy 版本已放弃（实机无法点亮/枚举，且需求已改为 QMK + VIA），保留目录仅作历史参考。

## 目录

```
firmware/keymaps/codex_micro_via_v1/   QMK keymap（唯一实现）
firmware/via/kb16_codex_via.json       VIA 定义
firmware/qmk-core-patches/             需要覆盖到 QMK 树的完整文件
firmware/apply-core-patches.sh         把 patch + keymap 装进 QMK 树
docs/                                  本文档
```

## 构建

### 环境

- QMK commit `f5db962110615fd263c3ebf9f0402e7c2b08fbe4`（`qmk` 1.2.0 验证过）。完整文件 patch 绑定此基线，安装脚本遇到其他 commit 会拒绝覆盖；请使用单独源码树，不要强行切换有改动的 QMK 工作区。
- Arm GNU Toolchain（`arm-none-eabi-gcc`，需要带 newlib `nosys.specs`）
- Python 3（生成/校验文档可选）
- `dfu-util`（刷写）

macOS 上用 Homebrew 的 `arm-none-eabi-gcc` 会因为缺 newlib 的 `nosys.specs` 失败，改用 Arm 官方 toolchain。

### 安装并编译

```bash
export QMK_HOME=~/qmk_firmware
./firmware/apply-core-patches.sh
qmk compile -kb doio/kb16/rev2 -km codex_micro_via_v1
```

生成 `doio_kb16_rev2_codex_micro_via_v1.bin`（当前约 51 KB）。这是本地构建产物，不要提交到仓库；HEX 位于 QMK 的 `.build/`。

### 回归测试

```bash
QMK_HOME=~/qmk_firmware python3 firmware/keymaps/codex_micro_via_v1/tools/run_tests.py
```

需要 Python 3、Clang 和上述 QMK 源码。二十八组灯光、十一组可靠性、十二组 OLED、四组共享休眠、两组启动 hook/模式、存储、VIA 坐标及休眠配置，共 60 项，使用 ASan/UBSan 和真实 QMK keycode 头文件；共享休眠直接编译 `poc_power.c`，USB/按键/迁移/指示器和板级 OLED hook 从生产源码提取。覆盖原有灯光/一小时策略以及首帧无 DOIO、十秒等待/锁定、居中文字和边距，不能代替实机验收；合成画面导出见 `oled.md`。

### 可选校验

```bash
qmk lint -kb doio/kb16/rev2 -km codex_micro_via_v1
```

构建完成后可以检查二进制里两套描述符是否都在：

```bash
python3 - <<'PY'
d = open('doio_kb16_rev2_codex_micro_via_v1.bin', 'rb').read()
print('codex', d.find(bytes.fromhex('3a306083')))
print('codex raw', d.find(bytes.fromhex('0600ff0901a1018506')))
print('via raw', d.find(bytes.fromhex('0660ff0961a1010962')))
PY
```

三个偏移都不应为 `-1`。

## 刷写

```bash
dfu-util -w -a 2 -d 1EAF:0003 -D doio_kb16_rev2_codex_micro_v0.4.8-qmk.bin
```

进入 Bootloader：按用户本机实物说明，先断 USB 拆外壳，露出 PCB 内部 RESET 并放在绝缘面；接回 USB，先启动上述等待命令，再短按内部 RESET 并松开。确认唯一 Maple `1EAF:0003`、alt 2 为 `Upload to Flash 0x8002000`，只写应用区；旧日志 RET 叫法仅保留历史，不意味着外壳有外露复位键。正常断电启动验收则不按 RET/内部 RESET，也不开 VIA，完整步骤见 `usage.md`。

如果 `dfu-util` 显示 `UNKNOWN` 或 `-a 2` 返回 `LIBUSB_ERROR_PIPE`，断电重进一次。

### 2026-10-30：刷入流水线 0.4.8-qmk 与正常冷启动

固件来源为 Actions `41041000839`，BUILD-INFO 的源码 `6242c8fe1dca9ffb52ffa880243cefa712cee5e5`、构建脚本 `6694bb320eb24949c1fbd772e91fd4dce9c09eba`；BIN SHA-256 `8deaf0da59ca51b900276e1b3225496559035ce364c5a39e2554ed7efaf7e988`，回退官方镜像 SHA-256 `0d1f21580b81d88f0e9e4a1bb87ae5a7a96f72677d12864651b6a0624cccac01`，刷前均已重新核对，Release 附件上传者为 github-actions[bot]。

按用户说明采用拆机内部 RESET 入口，监测捕获唯一 Maple `1EAF:0003`、devnum 60、路径 `32-1.3.1`、alt 2 / `0x08002000`，只下载一次。主体 50,832 字节 100% / Download done，复位返回 74 后未重刷；重新枚举为 Codex `303A:8360`，`sys.version`（4.6 ms）和 `device.status`（3.9 ms）均应答 `0.4.8-qmk`，宿主层号 1 即 QMK L3。未改 Bootloader/读保护、未做 Flash 读回，也未注入模拟灯光或重置 VIA 配置。

之后用户不按 RET/内部 RESET、不开 VIA，真正断电重插：只读监测从 VIA `D010:1601` 首次可见到 Codex `303A:8360` 为约 10.265 秒，新 HID 路径 `4295344044`，再次返回 `0.4.8-qmk` 并默认 L3；全程未发送 VIA 命令。用户目视确认“约 10 秒后进入 Codex，显示正常”，因此启动等待页/约十秒时长已有人工确认。枚举时间含系统检测和复位开销，不是从通电瞬间精确计时。

随后用户实机确认三项均正常：不足一秒短按不切层、长按约一秒回 L0 且屏幕显示 `1`、能返回 Codex。主机只读监测捕获实际 L3→L0→L1→L2→L3，变化出现在监测起点后 185.671 / 188.195 / 188.459 / 188.852 秒；这些是状态变化时刻，不是按住时长测量。约一秒是用户手按验收，精确 999/1000 ms 门限另由离线测试覆盖，不能宣称已用仪器测准一秒。

临时监测已在返回 L3 后自动结束，只读版本/层状态，不改键位、灯光或 EEPROM，不留下常驻程序；当前为 Codex L3。本次通过的是 10 秒正常冷启动与一秒切层/返回，不代表一小时休眠、VIA 改键全量或十三灯槽宿主支持重新实测。刷写日志 `/tmp/kb16-flash-v0_4_8-ci-20261030.log`，冷启动/切层观测 `/tmp/kb16-accept-v0_4_8-ci-20261030.log`。

### 历史冷启动等待页构建（0.4.7-qmk）

2026-10-30 用户授权刷机，并要求取消 DOIO 页、开机三十秒显示 `VIA WAITTING`。检查发现 QMK `keyboards/doio/kb16/kb16.c` 在用户 renderer 之前强占五秒绘制 DOIO；通过当前 keymap 的 `OLED_LOGO_TIMEOUT=0` 取消该路径，最终 ELF 不再链接 `render_logo`。新增 `poc_mode_via_waiting()` 提供实际等待状态，收到 VIA 命令后显示普通页，无命令三十秒超时后按原逻辑进入 Codex。未改 Bootloader、读保护、四层、灯光/休眠策略或宿主。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_boot_wait_v0_4_7_20261030.bin
SHA-256 70230ce56c341f85d3cf2587cf0d76c12426c6c7fcdf844e74dfadcfccc8affe
```

60 项 ASan/UBSan 离线检查及固定 QMK 基线编译通过。新增实际板级 OLED hook 的首帧/五秒/16 位回绕委托检查、模式等待/锁定/三十秒超时和屏幕文字逐像素/边距检查。链接映像 50,830 字节，对齐下载主体 50,832 字节，带 DFU suffix 的 BIN 为 50,848 字节，同目录有 HEX。`.data` 1,220、`.bss` 10,348、栈 3,072、剩余堆 5,836 字节；原 DOIO 位图/renderer 的无效路径被优化移除。版本、文字、向量表、DFU suffix CRC、双 Raw HID 描述符、源码/构建输入和官方回退 SHA-256 核对通过。

本版已刷入：一次性监测捕获 `1EAF:0003`、唯一 Maple alt 2、USB 路径 `32-1.3.1`，确认 bootloader 名称及 `0x08002000` 后仅下载一次。主体 50,832 字节达到 100% 且 Download done；复位阶段返回 74，未重复下载。随后 Codex `303A:8360` 在新 HID 路径 `DevSrvsID:4295341242` 枚举，sys.version（3.2 ms）和 device.status（3.9 ms）返回 `0.4.7-qmk`，宿主层号 1 对应 QMK L3。日志为 `/tmp/kb16-flash-v0_4_7-20261030.log`。未改 Bootloader/读保护，未做 Flash 读回或注入模拟任务灯；版本确认不代表新页面和一小时策略已完成目视/时序验收。请普通断电重插、不按 RET、不开 VIA，观察是否不再显示 DOIO、三十秒内显示 `VIA WAITTING` 后进入 Codex。若复位沿用 Codex 模式，不据此判定冷启动窗口失效。

### 历史一小时兜底与心跳续时构建（0.4.6-qmk，未刷入）

2026-10-30 用户将规则调整为 VIA 一小时空闲关闭，Codex 跟随下发并有一小时兜底；随后明确纠正心跳和重复报文都要续时。`poc_power.c` 统一控制 OLED/RGB，以输入和最近有效宿主 RPC/VIA 通信中较新的时刻计时。Codex 已接收灯态全部不发光时同步关闭，心跳不能重新点亮，呼吸低点不算关灯；USB 挂起最高优先级。休眠不改灯态或 EEPROM，实际下发与完整边界见 `lighting-compatibility.md`。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_host_power_v0_4_6_20261030.bin
SHA-256 d21f687b46cc63a672c6b8ec2182a574650f7b99bb3bc931282e1e64f4f110f7
```

57 项离线检查及固定 QMK 基线编译通过。链接映像 51,382 字节，对齐下载主体 51,384 字节，带 DFU suffix 的 BIN 为 51,400 字节，同目录有 HEX。`.data` 1,220、`.bss` 10,348、栈 3,072、剩余堆 5,836 字节，相比上版静态 RAM 增 8 字节。十三槽、RGB 原色及微调、USB 身份、四层/30 秒窗口和 OLED 六格布局不变。未刷入、未修改应用或注入模拟灯光；实机仍为 `0.4.2-qmk`，不能把模拟一小时和报文测试当作硬件验收。

### 历史休眠同步与扩展任务灯构建（0.4.5-qmk，未刷入）

2026-10-30 对齐 OLED 与 RGB 空闲时间及输入空闲时钟，默认均不空闲关闭；USB 挂起时二者关闭，恢复时重新点亮未变化的 OLED 帧。任务灯存储/渲染扩为十三槽 id 0–12，映射见 `lighting-compatibility.md`，输入仍为六个原生 AG 和七个 ACT。扩展任务优先于按压/环境，off 释放灯位，RGB 保留原色和已约定的 AG/环境微调。RPC 容量为 2048，并修复 off 遭省略效果的局部更新重新点亮。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_extended_tasks_v0_4_5_20261030.bin
SHA-256 4cb4281f7231084296ade1064f1262553f4be16b390c830e8c5bc6a08b9610bb
```

51 项 ASan/UBSan 离线检查及固定 QMK 基线编译通过。链接映像 50,970 字节，对齐下载主体 50,972 字节，带 DFU suffix 的 BIN 为 50,988 字节，同目录另存 HEX。`.data` 1,220、`.bss` 10,340、栈 3,072、剩余堆 5,844 字节；相比上版 `.bss` 增 1,164，主要用于额外七槽与 RPC 缓冲。OLED 仍为六格，未增加分页。构建产物的向量表、版本、DFU suffix CRC、Codex 身份、双 Raw HID 描述符及源码/构建输入一致性均通过检查；VIA 身份为运行时生成，另核对生成源码，不以二进制连续字节搜索替代校验。未刷机、未注入灯光、未修改应用；已安装 Cindy 仍只下发六路，扩展槽待宿主配套及实机验收。

### 历史 AG snake 呼吸构建（0.4.4-qmk，未刷入）

2026-10-30 用户将 AG 任意颜色的 snake 从固定快闪改为呼吸。复用现有原生 breath 的 0–100%×B 波形和宿主速度，0 暂停当前相位；不改 RGB、不回写原始效果和亮度，不对 AG 白灰 snake 叠加 Idle 常亮 5%。删除固定 5 Hz 分支与周期常量。第四排蓝色 snake 0–10%×B 呼吸、海绿 snake 常亮及其他环境效果、原生效果、OLED、四层和 30 秒 VIA 窗口均不变。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_ag_snake_breath_v0_4_4_20261030.bin
SHA-256 b98e873c83fe57f9bfd5008d7395d2faf8667b040931bc5b284c6980e0d731be
```

42 项 ASan/UBSan 离线检查和固定 QMK 基线编译通过。AG snake 检查数字/字符串、六槽、完整周期、三档亮度、速度变更/暂停/恢复、缺省速度、off 及 4096 组 RGB 透传，现有环境、按键、OLED 和 VIA 回归保留。链接映像 50,978 字节，对齐下载主体 50,980 字节，带 DFU suffix 的 BIN 为 50,996 字节，同目录有 HEX。`.data` 1,220、`.bss` 9,176、栈 3,072、剩余堆 7,008 字节不变。向量表、版本、DFU suffix CRC、二进制中的 Codex 身份/双 Raw HID 描述符和源码/构建输入一致性通过检查；VIA 身份在运行时生成，另核对其生成源码。未刷机、未注入模拟灯光、未修改宿主；实机仍为 `0.4.2-qmk`，待用户目视验收。

### 历史通用颜色识别构建（0.4.3-qmk，未刷入）

用户明确不应继续维护 GPT/Cindy 的精确 RGB 白名单，宿主的颜色、亮度、效果、速度才是原始依据；本轮确认保留 AG Idle 5% 与跑马转快闪，环境本地调整保留。生产代码删除所有 App 色值常量，通用整数 HSV 分类只返回色类；`apply_light_adjustments()` 仅修改本次输出副本，不回写宿主 c/b/e/s。暖白/冷白/灰保留各通道比例，蓝色类环境 snake 为 0–10%×B 呼吸，海绿色类 snake 保留常亮，显式 breath/solid/shallowBreath 不套这些环境例外。OLED 标签是灯色推断，不是独立业务状态；主题/品牌预览/录音可能误判，详见 `lighting.md`。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_generic_color_v0_4_3_20261030.bin
SHA-256 e21dd8d19c56de303839df16d4e79ff55de6df7aabb8c25048e9fd8ba6e12a83
```

40 项 ASan/UBSan 离线检查及固定 QMK 基线目标编译通过。新增通用颜色、深浅色、冷暖白/灰、海绿色变体、黑色基色有效动画、宿主参数隔离和 OLED 推断像素检查；4096 组 RGB 在 AG/环境原生 breath 下验证 63% 宿主亮度及暂停相位不被分类改写。链接映像 50,994 字节，对齐下载主体 50,996 字节，带 DFU suffix 的 BIN 为 51,012 字节，同目录有 HEX。`.data` 1,220、`.bss` 9,176、栈 3,072、剩余堆 7,008 字节，与已刷版相同；没有动态分配。版本、向量表、DFU suffix CRC、双描述符、源码/构建输入一致性通过检查，另核对生产源文件不再含旧 App 色值常量。未刷机、未向实机下发模拟灯光、未修改宿主 App；实机最后确认仍为 `0.4.2-qmk`，不能把本版离线结果当成实机验收。

### 历史 Cindy 颜色兼容构建（0.4.2-qmk，已刷入）

修复用户反馈的第四排运行蓝光未明显降亮、OLED 状态一直 OTHER。本机已安装 Cindy 构建（sourceCommit `b3dd8436228135aa8be9827d204e4e5eaf9316b4`）使用运行 `#4C6FFF`、等待 `#FFA000`、完成 `#35C759`、错误 `#FF453A`，不是旧代码只识别的 GPT 色。新增精确状态色别名，保留所有宿主原色；两套运行蓝色 + 环境 snake 均为 0–10%×宿主亮度呼吸。Cindy 默认环境 B=0.7 时峰值 7%，AG 原幅度不变；录音、白色处理、其他效果、品牌预览/未知色均不扩展降亮或状态猜测。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_cindy_palette_v0_4_2_20261030.bin
SHA-256 122a1c9347556ce819b19a56253afd4d4475c76922129d1d63d62f70449e7ad0
```

35 项离线检查及固定 QMK 基线目标编译通过，新增回放在修复前可复现运行蓝光未被降亮，修复后通过；另覆盖 Cindy 状态语义与实际 OLED 标签像素。链接映像 50,910 字节，下载主体对齐为 50,912 字节，带 DFU suffix 的 BIN 为 50,928 字节；同目录有 HEX。`.data` 1,220、`.bss` 9,176、栈 3,072、剩余堆 7,008 字节，不增加静态 RAM。向量表、DFU suffix CRC、版本、双描述符和源码/构建输入一致性检查通过。

2026-10-30 16:40 经已启动的 RET 监测捕获 `1EAF:0003`，确认 STM32duino alt 2、应用地址 `0x08002000` 和 USB 路径 `32-1.3.1` 后只下载一次，主体 50,912 字节达到 100%。复位返回 `74` 后不重复刷写；随后 Codex `303A:8360` 在新 HID 路径 `4295331337` 枚举，Cindy 灯光宿主也记录重新连接。16:41 的 `sys.version`（4.8 ms）和 `device.status`（3.9 ms）均返回 `0.4.2-qmk`，首次核验宿主层号 1 对应 QMK L3。目标和官方回退镜像哈希已核对，未改 Bootloader/读保护，未做 Flash 读回。刷后再跑 35 项离线检查全部通过；未修改/重启 App，也未发送模拟任务/灯光，保留真实宿主状态。第四排蓝光幅度、真实任务标签和录音等视觉表现仍待用户确认，不能把 RPC 成功视为全部实机验收。

### 历史运行环境降亮构建（0.4.1-qmk，已刷入）

仅把第四排当前任务运行提示（ambient/underglow 蓝 `#304FFE` + snake）改为 0–10%×宿主亮度同步呼吸；宿主亮度 50% 时峰值为 5%。录音海绿仍按宿主亮度常亮，白色处理和其他颜色的 snake 仍为 0–100% 呼吸，蓝色的显式 solid/breath/shallowBreath 不变。保留 `0.4.0-qmk` 的 OLED、四层、EEPROM、切层白光/5 秒退出和 30 秒启动逻辑。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_running_ambient10_v0_4_1_20261030.bin
SHA-256 a99a05243b5b4fe830c93543d64995808b8ee3a162c9692a6dac5346b206d720
```

32 项离线检查及固定 QMK 基线目标编译通过；新增数值/字符串效果、0/50/100% 宿主亮度和范围隔离检查，确认录音、处理、其他颜色/效果、AG 及局部更新不受运行降亮影响。链接映像 50,858 字节，下载主体对齐为 50,860 字节，带 DFU suffix 的 BIN 为 50,876 字节；同目录有 HEX。`.data` 1,220、`.bss` 9,176、栈 3,072、剩余堆 7,008 字节，与上一版相同。向量表、DFU suffix CRC、版本、双描述符及源码/构建输入一致性检查通过。

2026-10-30 16:27–16:28 经 RET 捕获 `1EAF:0003`，确认 STM32duino alt 2 为应用地址 `0x08002000`、USB 路径 `32-1.3.1` 后仅下载一次，主体 50,860 字节达到 100%。下载完成后复位返回 `74`，未重复写入；随后 Codex `303A:8360` 在新 HID 路径 `4295301253` 枚举。`sys.version`（2.2 ms）和 `device.status`（3.9 ms）均返回 `0.4.1-qmk`，宿主层号 1 对应 QMK L3。未修改 Bootloader/读保护；刷前官方回退镜像 SHA-256 `0d1f21580b81d88f0e9e4a1bb87ae5a7a96f72677d12864651b6a0624cccac01` 已核对。尚未做 Flash 读回或 VIA 配置逐项检查；本轮未发送模拟灯光报文，新第四排呼吸幅度及 OLED 画面仍待用户目视验收，不能仅凭版本应答判定这些功能已通过。

随后只读复查仍返回 `0.4.1-qmk`，状态层号变为 2（QMK L0，普通第 1 层）。这是运行中的层状态变化，不是刷写失败；初次版本核验时的 L3 不是持续锁定。观察 Codex 灯效前应先用 `TO(3)` 返回 L3，不能把普通层 RGB 当作任务环境灯。

用户随后确认第四排已呼吸、AG 与 OLED 基本显示正常，但感觉蓝光并非低亮度、任务状态一直 OTHER；这不是运行降亮或标签语义已通过。只读复查版本仍为 `0.4.1-qmk`、L3；定位到已安装 Cindy 的另一套 RGB，修复见上方 `0.4.2-qmk`。

### 历史 OLED/实时键值构建（0.4.0-qmk，未刷入）

按最新用户确认实现：左右至少 6 px、上下至少 4 px 留边；切入 L3 显示旧终端 Logo+CODEX 约 1 秒，再显示已有六个 AG 的状态。普通 L0–L2 居中显示 1/2/3；成功入队的实际 USB 输出临时替换数字，按住保留，全部松开或瞬时动作后约 900 ms 恢复数字。长提示最多两行；使用 6KRO/NKRO、媒体/系统和鼠标报告，跟随 VIA 改键、宏和双功能键，不显示输入法/应用最终文字，不保存输入历史。包含第四排环境呼吸及录音海绿常亮，四层、EEPROM、切层和 30 秒启动规则不变。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_oled_live_keys_v0_4_0_20261030.bin
SHA-256 cdd03632e0a08ce5befffaa02f01b058a3994c0d55aeb7227249f7fa19db02bb
```

30 项离线检查和当前 QMK 目标编译通过；未启用 `POC_OLED_INPUT` 的上游 `codex_micro_upstream` 也重新编译通过（49,272 字节），新增观察默认不影响其他 keymap。当前链接映像 50,826 字节，下载主体对齐为 50,828 字节，带 DFU suffix 的 BIN 为 50,844 字节；同目录有 HEX。`.data` 1,220、`.bss` 9,176、栈 3,072、剩余堆 7,008 字节；keymaps 160、encoder_map 48 字节。向量表、suffix CRC、双描述符、版本和源码/构建树一致性通过检查；六张合成画面已查看，像素边距通过，不代表物理屏幕遮边已实测。当前未刷机，实机仍为 `0.3.0-qmk`。

### 历史环境呼吸构建（0.3.2-qmk，未刷入）

第四排四灯的环境 snake 提示由快闪改为 0–100%×宿主亮度同步呼吸，速度跟随宿主（0 暂停）。蓝色运行、白色处理提示呼吸；录音海绿 snake 继续常亮、完成提示常亮，六个 AG 的 snake→5 Hz 快闪不变。原色、切层按住白光/5 秒退出、四层和 30 秒启动规则不变。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_ambient_row4_breath_20261030.bin
SHA-256 a82bcef29f936b876729e0bf7271faf3a6046431cd16090371f25bbec7ec58fb
```

25 项离线检查和固定 QMK 基线编译通过；覆盖四灯同步呼吸的低点/半亮/峰值/回落、全局亮度、数字/字符串效果、preview、速度与暂停、录音常亮及 AG 隔离。链接映像 47,234 字节，下载主体对齐为 47,236 字节，带 DFU suffix 的 BIN 为 47,252 字节；同目录有 HEX。`.data` 1,216、`.bss` 7,952、栈 3,072、剩余堆 8,240 字节，keymaps 160、encoder_map 48 字节。向量表、DFU suffix CRC、版本、双描述符和源码/构建树一致性通过检查。尚未刷入，实机仍为 `0.3.0-qmk`，不能将离线结果当作新灯效目视验收。

### 历史环境四灯构建（0.3.1-qmk，未刷入）

只把 ambient/underglow 从 MIC 两灯扩为第四排全部 LED 12–15（切层键、ACT10/ACT11/ACT12）；保留原色、亮度、录音海绿常亮和一般 snake→5 Hz 同步快闪。环境提示优先于该排 ACT 按压白光，切层键按住白光仍优先，5 秒退出保持。未改 USB、四层、EEPROM 或 30 秒启动逻辑，未实现此前讨论的直接 Codex/双接口方案。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_ambient_row4_20261030.bin
SHA-256 345b0fc0d2bd1db9002555ea13195ac9437307be823aeac6ad0e9a185bfed8de
```

24 项离线检查及固定 QMK 基线编译通过。链接映像 47,246 字节，下载主体对齐为 47,248 字节，带 DFU suffix 的 BIN 为 47,264 字节；同目录有 HEX。`.data` 1,216、`.bss` 7,952 字节，栈 3,072、剩余堆 8,240 字节，与上一版一致；keymaps 160、encoder_map 48 字节。向量表、DFU suffix CRC、版本、双描述符和源码/构建树一致性通过检查。实机仍为下面的 `0.3.0-qmk`，四灯效果尚未刷写/目视验收。

### 已刷四层构建（0.3.0-qmk）

L0–L2 执行普通 VIA 改键，L3 固定 Codex；VIA 显示四页且均可保存读回，但第四页不改变实际按键/编码器。默认 Codex L3，`TO(3)` 返回，L3 左下角长按 5 秒退 L0，OLED 只显示实际 0–3 层号。包含录音海绿常亮及此前协议/灯光修复，30 秒身份选择逻辑不变。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_four_layers_codex_l3_20261030.bin
SHA-256 c195f101db1aee166cebc70fda3623e56adde72cea078773910210446d236e5c
```

2026-10-30 已通过 22 项离线检查和固定 QMK 基线编译。链接映像 47,230 字节，对齐后下载主体 47,232 字节，带 DFU suffix 的 BIN 为 47,248 字节；同目录有 HEX。`.data` 1,216、`.bss` 7,952 字节，栈预留 3,072 字节，剩余堆 8,240 字节。ELF 中 keymaps 为 160 字节、encoder_map 为 48 字节，均为四层。向量表、DFU suffix CRC、版本、双 Raw HID 描述符及源码/构建树一致性通过检查。

旧键位/旋钮/宏的 EEPROM 起址保持，未使用空间只作地址兼容，不是第五层。一次迁移普通 L0–L2 中目标旧 L4 的 TO/MO/DF/PDF/TG/OSL/TT/LT/LM 动作到 L3，第四页和其他键值不重置。测试覆盖占位页保存但不执行、后续编辑不重复覆盖、默认层/RGB/OLED 与 L3 长按退出。刷前仍须导出 VIA 配置；QMK/VIA 自身配置有效性检查在其他构建/导入场景下仍可能重置配置。

2026-10-30 已经 RET/Maple DFU 刷入：`1EAF:0003`、alt 2、路径 `32-1.3.1`，下载主体 47,232 字节达到 100%，未改 bootloader/读保护。复位步骤返回 `74`，未重复刷写；随后观察到 VIA `D010:1601`（新路径 `4295290744`）及自动进入 Codex `303A:8360`（新路径 `4295290822`）。`sys.version` / `device.status` 独立请求分别于 2.3 / 3.0 ms 返回 `0.3.0-qmk`，默认宿主层号 1 即 QMK L3。未做 flash 读回。

按长按退出、旋钮返回的测试指令后，只读 `device.status` 连续监测捕获实际 L3→L0→L1→L2→L3，变化约在监测启动后 22.211 / 24.914 / 25.395 / 25.873 秒。用户随后确认长按 5 秒回 L0、旋钮 B 三次按压依次进入 L1/L2/L3，OLED 编号均正确，与协议状态一致；不是独立精测按键按住时间。临时检测已结束，不修改键位、层或灯光，不留常驻程序。VIA 第四页读写、旧配置全量保留和新录音常亮仍待各自验收。下面旧五层记录不能替代新版其他项目验收。

### 历史：已刷修复构建（0.2.0-qmk，五层）

`0.2.0-qmk`：AG 不依赖灯光分配、编码器不重复、VIA 报告边界/写入保护、控制 SET_REPORT、OLED 六槽状态及切层返回修正；Idle 常亮 5%，普通常亮 100%，呼吸 0–100%，均尊重宿主全局亮度。新默认 L3 返回 L4，不覆盖已保存的 VIA 配置。

产物在仓库外，2026-10-30 已通过 RET/DFU 刷入：

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_fixed_idle5_breath100_20261030.bin
SHA-256 78a520ff5900b1c86b4ec56b7c8c5c431eca0702755ef160644807655b668948
```

主体 49,844 字节，带 DFU suffix 的 BIN 为 49,860 字节；同目录有 HEX。ELF 的 `.data` 为 1,220、`.bss` 为 8,072 字节，栈预留 3,072 字节，剩余堆 8,112 字节。向量表、两套 USB 描述符、源码与 QMK 构建树一致性均通过检查。首刷 `15472a93…` 是旧的 10% 灯光对照版，不是这个修复构建。

实机记录：捕获 `1EAF:0003` 的 STM32duino alt 2，下载主体 49,844 字节达到 100%；`dfu-util` 完成下载后复位返回 `74`，随后 Codex Raw HID 以新设备路径重新枚举。`sys.version` 和 `device.status` 均返回 `0.2.0-qmk`，并非只凭本地构建判断已更新。四项 RPC 应答约 2.1/3.0/3.0/6.9 ms；用户已分别目视确认八组灯光，包括 AG 基色/Idle/呼吸、半亮/全灭、本地按住反馈及 MIC 三色快闪/白色常亮/提示清除。完整记录见 `lighting.md`。未做 flash 读回或光度测量，其余物理交互仍需逐项验收。本次 RET 已成功进入 Maple DFU，不需要为此次刷写改试 BOOT。

### 历史：录音常亮构建（0.2.1-qmk，五层）

仅将 ACT10/ACT11 的海绿录音 `snake` 提示改为常亮，颜色、亮度、关闭/清除和 AG 灯效保持原规则。19 项离线检查和 QMK 编译通过，尚未刷入；用户正在录音时不自动重启设备。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_recording_solid_20261030.bin
SHA-256 c1f8123cb6c5b2d16080152bec4f0a73175fc752cfeac02842b3d6a13e8a2690
```

主体 49,860 字节、BIN 49,876 字节；同目录有 HEX。`.data` 1,220、`.bss` 8,072 字节，栈/堆预算不变。实际生效需另行 RET/DFU 刷入；此前 `0.2.0-qmk` 的海绿快闪目视结果不代表这个常亮变更已实测。

### 历史：层号/返回修复版（0.2.2-qmk，五层，未刷）

包含 `0.2.1-qmk` 的录音常亮；首次以 Codex 身份启动时对旧默认旋钮 B 的四层循环进行一次性检查，仅将 L3 的 `TO(0)` 改为 `TO(4)`，保留其他键位、旋转配置和宏。自定义循环不自动修改，之后 VIA 再改的内容不反复覆盖。L4 长按 5 秒退回 L0 在两种 USB 身份均可使用，但不改变身份。

OLED 仅显示 `LAYER 0`–`LAYER 4`，不再显示图标、任务标签、功能名称或弹窗。20 项离线检查与 QMK 编译通过，尚未刷入。

```text
/Users/chenzhuyu/Downloads/海康威视/固件构建/doio_kb16_rev2_codex_micro_via_layer_return_oled_20261030.bin
SHA-256 2246f1827862fa0793e39f04277de535a3ae4e372e8cac2b0e52f9aa94b7a5e5
```

链接映像 46,894 字节，加入 2 字节对齐后烧写数据为 46,896 字节，带 DFU suffix 的 BIN 为 46,912 字节；同目录有 HEX。`.data` 1,216、`.bss` 7,960 字节，栈预留 3,072 字节，剩余堆 8,232 字节。

迁移测试覆盖旧默认循环只改一个键、布局标志和其他键不变、自定义循环不改、已经含 `TO(4)` 不改、迁移后用户再改不会被覆盖；OLED 测试覆盖 0–4 层即时刷新、任务更新和弹窗不再遮挡层号。实机需检查 `sys.version` 为 `0.2.2-qmk`，再长按左下角进入 L0、按旋钮 B 经 L1/L2/L3 返回 L4，并核对 OLED 实际编号。

## 硬件验收

刷入后按顺序验证；先区分下载、重新枚举和具体功能的结果，不能因复位返回非零就重复盲刷。无法枚举时使用 RET 回退官方应用固件，绝不擦 Bootloader：

1. 冷启动 30 秒内打开 VIA，能识别 `D010:1601`；改一个 Layer 0 键位并测试。
2. 拔插后不打开 VIA，30 秒后设备以 `303A:8360` 重新枚举，ChatGPT 能识别为 Codex Micro。
3. 6 个 AG 键事件正常，6 个任务灯跟随 AG 位置。
4. ACT06-09/12、ACT10/ACT11 正常。
5. 旋钮 C 的 `ENC_CC/CW/SW` 正常，每格仅一个旋转事件；旋钮 A/B 触发 X/Y 四方向摇杆。
6. L3 左下角长按 5 秒进入 L0，普通层通过 VIA 配置的 `TO(3)` 返回 L3；没有可进入的 L4。核对旧 L4 目标迁移且其他键位/宏未重置。
7. VIA 显示四页，第四页按键/旋钮可写入读回，但运行仍为固定 Codex；前三页改键实际生效。
8. OLED 留边，Codex 切入 Logo+CODEX 后进入六任务页，普通层为居中 1/2/3，实际输出键临时替换、松开约 900 ms 恢复；核对默认层、VIA 改键、宏/双功能/媒体/鼠标提示不失真。按 `lighting.md` 核对第四排环境呼吸、录音海绿常亮及 AG；未实测不得写成通过。
9. 能进入 Bootloader 并刷回官方 VIA 固件。

## 提交

- commit：`type(scope): 简述`，中文，≤50 字符，结尾不加句号。
- 一个 commit 只做一件事。
- 同步更新 `CHANGELOG.md` 和相关文档。
- 需求/决策/踩坑回写到 `AGENTS.md` 或 `docs/`。
