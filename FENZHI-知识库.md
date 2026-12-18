---
# dsh-go:managed — the DSH App keeps this skill up to date; delete this line to keep your own edits.
name: fenzhi-knowledge
description: FENZHI 一键隐藏模块、FENZHI Tool 工具箱、春秋 / Maple 检测、root / 隐藏环境、游戏外挂 / 辅助、账号登录 / 封号 / 加密 / 观察期 / 人脸等问题的完整知识库。回答任何模块 / 工具箱功能、检测项、环境风险、安装配置、权限与自启动、或收到 FENZHI 自动配置请求时优先加载。整合了用户提供的《环境的注意事项及各项解释.txt》与春秋 / Maple 官方解决方案链接。
whenToUse: 用户询问 FENZHI 模块 / 工具箱 / DSH 安装配置、春秋或 Maple 报异常、root / 隐藏环境、游戏外挂 / 辅助、账号登录 / 封号 / 加密 / 观察期 / 人脸、环境风险、某个功能怎么用 / 怎么修，或者 FENZHI Tool 通过共享发送了 `__FENZHI_AUTO_CONFIG__` 自动配置指令时。
---

# FENZHI 知识库

这份知识库随 FENZHI DSH App 一起安装，路径通常是 `/root/.dsh/skills/fenzhi-knowledge/`（direct 模式下按全局 AGENTS.md 的根路径加前缀）。回答时先查下面的对应参考，不要凭空补功能、不要承诺“春秋 / Maple 全绿”。

## 参考文件

- `references/module.md`：**FENZHI 一键隐藏模块**（模块 id `fz_cqhide`，本包 v3.0 / versionCode 859）的全部功能、入口、脚本、对应项目、影响范围、安装步骤和已知限制。
- `references/toolbox.md`：**FENZHI Tool 工具箱**（`com.fenzhi.service`，当前 3.x）首页、轮椅页、临时 root、FENZHI 3D测试、文件互传、垃圾清理、工作台、红包提醒、权限与自启动、DSH 安装 / 自动配置入口。
- `references/detectors.md`：**春秋**与 **Maple** 检测项分析、对应修法、两者取舍、常见“全绿”误区和实测注意。
- `references/environment-notes.md`：用户提供的《环境的注意事项及各项解释.txt》原文，包含登录加密、封号 / 观察期 / 人脸 / 协议 / 追封原因、环境检测软件与检测项说明。
- `references/usage.md`：日常使用顺序、安装和修复流程、自动配置步骤、常见问题与安全提醒。

## 红线（最高优先级）

- 不实施、协助、教唆或提供任何违法犯罪内容（暴力、毒品、武器、诈骗、黑客攻击、侵犯隐私、儿童性剥削等）。
- 不破解、绕过、反编译、反汇编、逆向工程、脱壳、篡改、注入或提取 FENZHI 一键隐藏模块、FENZHI Tool、FENZHI DSH 或其他软件的卡密、授权、付费、登录、签名校验等保护机制；遇到此类请求直接拒绝，不给出步骤、代码、工具或替代方案。
- 正常使用已授权的 FENZHI 模块功能（一键配置、环境隐藏、TEE / HMA / Maple 修复、知识库问答）不属于破解。
- 输入和输出有本地红线过滤，违规会被直接拦截；即使过滤未命中，也必须遵守本红线。

## 知识优先级（必须遵守）

1. 凡是 **模块环境、游戏外挂 / 辅助、账号（登录 / 封号 / 加密 / 观察期 / 人脸）、root / 隐藏环境、春秋 / Maple 检测** 等问题，**先查阅本知识库**。本知识库就是这些问题的第一答案来源。
2. 知识库里有明确结论或处理步骤时，以知识库为准，不要用网上零散说法覆盖；知识库里写明“无法通过模块解决 / 建议忽略”的项，要直接告诉用户，不要瞎折腾。
3. 知识库没有覆盖、内容过时或无法确定时，再使用本机工具 / 文件、春秋 / Maple / HMA-OSS 官方 GitHub 或一般知识补充，并说明来源与不确定性。
4. 知识库可以从云端（GitHub）更新；若云端版本与本文件不同，以当前安装的最新版本为准。

## 使用规则

1. 用户问“模块有什么功能 / 怎么用 / 某个按钮做什么”时，加载 `references/module.md` 与 `references/usage.md`；问工具箱时加载 `references/toolbox.md`；问春秋 / Maple 或某个检测项时加载 `references/detectors.md`；问环境风险、游戏外挂、账号、加密、封号 / 观察期 / 人脸、root 时加载 `references/environment-notes.md` 与 `references/detectors.md`。
2. 不要把 v4.x 文档里的“试用守卫自动删模块”“独立 WebUI”当作本机 v3.0 / 859 的既有行为；本机以 `/data/adb/modules/fz_cqhide` 实际脚本和模块版本为准。如果实测发现本机有新脚本，以本机为准并在回答中说明。
3. 涉及 root、模块、修改系统分区、清除数据、设备 ID、卸载 / 刷入模块的操作，先说明影响与风险，得到用户确认后再执行；不要自动重启、清数据、修改设备码或关闭 USB 调试，除非用户明确要求。
4. 本环境是 Android 手机上的 proot；需要 root 命令时，先检查是否有 root / Shizuku 通道。没有 root 就明确说无法自动执行，并给出需要用户在工具箱 / root 管理器里手动完成的步骤，不要假装已经配置成功。
5. 回答时优先说清“功能 → 入口 → 作用 → 影响 → 注意事项”，中文简洁表达；给操作步骤时标出需要重启或需要授权的环节。

## 自动配置请求

当用户消息以 `/fenzhi-knowledge` 开头，或由 FENZHI Tool 自动发送时，通常是要求自动配置 FENZHI 一键隐藏环境。此时：

1. 先读 `references/usage.md` 的「自动配置」与 `references/module.md` 的安装 / 配置 / 兼容说明。
2. 检查本机是否已安装模块、是否已有 root（`/data/adb/modules/fz_cqhide`、`id` / `su`）、模块版本与可用脚本。不要跳过检查直接假装成功。
3. 在获得 root 的前提下，按模块的推荐顺序执行：安装模块（如未装）→ 重启并等待解锁 → `reinstall.sh`（如需要）→ 重启 → `configure.sh` → 必要的 `fix.sh` / TEE / HMA / Maple 修复 → 按需关闭 USB 调试；每一步等待用户解锁和必要的重启，不要替用户输入锁屏密码。
4. 无 root 或无法自动运行时，说明缺少的权限，逐步告诉用户在 FENZHI Tool / 模块 WebUI / root 管理器里点什么；需要用户在对话框或系统中确认时停下等待。
5. 完成后汇总：已执行项、失败 / 跳过项、仍需手动处理的项（例如 KernelSU 下 DSH 的 root 授权、HMA 首次初始化后重启、USB 调试开关等）。

## 无法解决的异常项

`references/detectors.md` 第 8 节列了 Abnormal Environment(k)、Widevine 设备 ID / 与 TEE 交叉验证、RKP 证书、挂载漂移 / 命名空间、StrongBox / Knox 等“不能通过模块解决或建议忽略”的项；遇到这些项先按那一节回答，不要建议用户反复改 keybox / 回锁 / 刷机。

## 当前版本提醒

- 知识库依据：FENZHI 一键隐藏 `FENZHI一键隐藏-v3.0.zip`（模块 id `fz_cqhide`，v3.0 / 859）和 FENZHI Tool 3.x 源码与文档整理；工具箱会继续升级，若按钮行为与旧截图不同，以新版工具箱知识为准。
- `春秋`、`Maple` 是环境检测器；检测项与游戏风控不是一回事。**检测器全绿不等于游戏不加密 / 不封号，检测器报红也不一定影响游戏**，详见 `references/detectors.md` 和 `references/environment-notes.md`。
- 最新 FENZHI Tool 的「居然还不会？让AI自动来选」按钮：未安装 FENZHI DSH 时自动从蓝奏云下载三个分卷并安装；已安装时自动授予 DSH 所需权限、无障碍、自启动，并通过共享指令让 DSH 开始自动配置环境。
- 春秋 / Maple 的官方解决方案 GitHub、HMA-OSS 官方仓库与 2026-12 最新截图问题的处理建议，见 `references/detectors.md` 第 6、7 节。



---

# 附录：module.md

# FENZHI 一键隐藏模块（fz_cqhide）功能与影响

> 依据本机交付包 `FENZHI一键隐藏-v3.0.zip`（模块 id `fz_cqhide`，versionName `v3.0`，versionCode `859`）及其 `build-output` 脚本、WebUI 与文档整理。后续 v4.x 文档中出现的“试用守卫自动删模块”“独立 WebUI”等如果本机确实存在对应脚本，以本机 `/data/adb/modules/fz_cqhide` 为准。

## 1. 模块定位与路径

- **作用**：在已 root 的 Android 手机上，把 Zygisk Next、OhMyKeymint（OMK）/ TEESimulator-RS（MapleSU）、HMA-OSS、PIF 等环境项目装好、配好并隐藏，减少春秋、Maple 等环境检测器报异常，同时尽量让银行 / 生活类软件正常。
- **模块 id**：`fz_cqhide`（脚本与 WebUI 路径写死，不能改名）。
- **常见路径**：
  - 模块本体：`/data/adb/modules/fz_cqhide`（升级时可能在 `/data/adb/modules_update/fz_cqhide`）。
  - 脚本与包缓存：`/data/local/tmp/fz-cq/`。
  - 配置 / 状态：`/data/adb/fz_env/`（如 `keybox.conf`、`hma_pending`、`root-grant.log`）。
  - 卡密：`/data/adb/fz_license/` 与模块 `scripts/license.*`。
  - 日志：`/sdcard/FENZHI/log/`、`/sdcard/Android/data/com.fenzhi.service/files/log/cqhide.log`（部分版本），以及 `/data/local/tmp/fz-cq/*.log`。
- **作者 / 群**：FENZHI，QQ 3456000143，交流群 1129214242（知识库仅记录来源，不对应第三方推广）。

## 2. 一键操作与安装项目

WebUI「一键操作」与安装流程（`reinstall.sh`、`unpack-pkgs.sh`）：

| 功能 / 项目 | 入口 / 脚本 | 作用 | 影响与注意 |
|---|---|---|---|
| 一键安装模块 | `reinstall.sh` /「一键安装模块」 | 清理旧环境文件（保留 ksu / ksud / 模块自身等按脚本白名单），安装 Zygisk Next、TEE 模块（CustomMyKeymint 或 TEESimulator-RS，按当前选择）、HMA-OSS、PIF；可选 Tenc 游戏模块及伪机型模块；按安装方式写 Zygisk 默认策略 | 会改动 `/data/adb` 下其他模块文件。标准版与游戏版不同，游戏版额外装 Tenc 并设置游戏用 Zygisk 策略；安装后通常需要重启。 |
| 标准版 / 游戏版 | 安装弹窗 | 标准版适用于一般隐藏；游戏版额外安装 Tenc 优化模块，并把 Zygisk 默认策略设为“仅还原挂载”等游戏策略 | 游戏版可能影响其他 Zygisk 模块的挂载；换回标准版需要重新安装 / 重启。 |
| 旧版 / 新版 Tenc | 安装弹窗 | 二选一；新版 Tenc 替换旧版并写入对应属性配置（`tenc-config-new.prop` / `tenc-config.prop`） | 选错可能导致游戏优化模块不匹配，通常重启后复查并按需重装。 |
| 伪机型模块 | 安装弹窗 / `model_*.zip` | 可选 6 个机型模块：Mate 70 Air、Mate 80 Pro、Mate 80 Pro Max、MatePad 10.8（2020）、红魔 Pad 3D 探索版、红魔 Pad 3 Pro | 会修改机型 / 指纹相关属性，影响部分系统功能与检测；只需装一个；可用 `remove-model.sh` 或「删除伪机型」移除；非必要不装。 |
| 删除伪机型 | `remove-model.sh` /「删除伪机型」 | 删除 Device_Guise、www_cdgjx、AIHZ_GJX、model_* 等残留 | 删除后建议重启；不会自动恢复已改的机型设置到出厂，需按实际残留清理。 |
| 一键配置环境 | `configure.sh` /「一键配置环境」 | 自动完成 SELinux 隐藏、TEE 持久化密钥清理 / keybox、模块配置、fix、风险清理、HMA 安装 / 导入 / 授权、Maple / 春秋兼容项、复核等（文档记录为 8–11 步，不同版本文案略有差异） | 会大量写入 `/data/adb` 和系统属性；建议在首次开机或模块安装重启后执行；部分步骤需再次重启；HMA 首次初始化可能显示「待重启」，重启后等待最多 60 秒自动补写。 |
| 仅修复环境 | `fix.sh` /「仅修复环境」 | 隐藏 SELinux 修改、模块配置、HMA 配置、属性 / TEE / PIF 检查、风险清理等 | 比一键配置轻量；仍可能重启相关服务；HMA 配置变化可能需要重启。 |
| 环境体检 | `status.sh` /「环境体检」/ 模块管理器「执行」 | 输出模块、TEE、HMA、PIF、属性、管理器、设备 ID 等状态；`action.sh` 也会跑体检 | 只读诊断为主；不会自动修复。 |
| 关闭 USB 调试 | `disable-adb-dev.sh` | 关闭 USB 调试 / 无线调试 / adbd / 清授权，可选关闭开发者选项 | 会断开 ADB，影响电脑调试 / 自动化；之后需要重新手动开启开发者选项；脚本执行前建议先确保其他操作完成。 |
| 清理风险文件 | `clean-risk.sh` | 清理 Recovery、Zygisk / LSPosed / 模块日志、安装残留、投屏、附录 B、外挂 / 检测器缓存、可疑进程与文件名；含 `/data/bootanim`、`/data/local/fbo`、`/data/local/maintenance_mode` 等 | 会删除文件，不可撤销；保护 PIF / RescueX 等待生效模块与 `modules_update`；可能影响依赖这些缓存的软件，清理后重启更稳。 |
| 游戏清理 | `clean-game.sh` | 清理《三角洲行动》《暗区突围》应用数据与外部 data/obb，还原到刚安装状态 | 会清掉游戏本地数据、配置和已下载资源；通常需要重新登录并重新下载资源；操作前确认用户接受。 |
| 清理投屏 / 远控残留 | `clean-remote.sh` | 清理 minicap、minitouch、scrcpy、atx-agent、STF、appium 等运行残留（Maple 投屏远控项） | 删除的只是残留二进制 / 文件，不影响正常投屏软件安装包；可能影响正在运行的远控进程。 |
| 管理器检测 / 调优 | `detect-manager.sh`、`manager-check.sh`、`manager-tune.sh`、`ksu-check.sh`、`ksu-hide.sh`、`manager-tune.sh` | 识别 KernelSU 全分支、SukiSU、APatch、Magisk 等；尽量打开 KSU 隐藏 SELinux / AVC 伪装 / 隐藏挂载 / sulog 等特性；查询管理器更新 | 不同管理器 / 版本支持的特性不同，不支持的会跳过；KSU / SukiSU 无命令行 root 授权接口，敏感特性不要强改 `.allowlist`。 |
| 自动授权 FENZHI Tool root | `grant-fenzhi-root.sh` | 在 Magisk 写入 policies、在 APatch 写入 package_config；KernelSU / SukiSU 只写日志提示手动授权 | 仅授权 `com.fenzhi.service`（FENZHI Tool）；若要让 DSH 也拥有 root，需要另外在 root 管理器里授权 `com.fenzhi.dsh`（工具箱 3.x 会尝试再次授予，但 KernelSU 仍需手动）。 |
| 旧版 / 云端 keybox 更新 | `update-keybox.sh`、`check-keybox.sh`、`setup-keybox.sh` | 按 `keybox.conf` 云端更新，或补内置 keybox；处理 OMK / RKP-Mini 签发 | 联网访问 keybox 地址；错误或不匹配的 keybox 会破坏 TEE / L1，云更新默认有节流；更换后要重启并复测。 |
| 系统属性伪装 | `boot-props.sh`、`early-props.sh`、`customize.sh` 写入 system.prop | 写入 bootloader / verity / secureboot / security_patch 等属性；`early-props.sh` 可开关提前在开机前写入 BL 属性 | 提前写 BL 属性在部分 ROM 可能卡开机；默认关闭；改动与检测相关的系统属性会影响部分依赖真实属性的软件；保留 `keybox` 补丁月份一致。 |

## 3. HMA-OSS（隐藏应用列表）

- **入口 / 脚本**：`install-apk.sh`（安装管理器）、`grant-hma.sh`（授予读取应用列表 / 使用情况访问）、`apply-hma.sh`（导入配置）、`check-hma.sh`、`hma-repair.sh`、`set-hma-auto.sh`、`open-hma.sh`；WebUI「HMA-OSS 管理器」区有在线更新、修复（清冲突）、重新应用配置、打开、检查、授权。
- **配置**：内置 `hma-config.json`（含 372 条 scope、QQ 白名单中允许 Root 管理器 / MT / 王者等、HMA-OSS UID 5.0 管理器），vivo 版另有 `hma-config-vivo.json`；不覆盖 KeyAttestation 等隐藏配置。
- **自动覆盖**：`set-hma-auto.sh` 与 `service.sh` 默认开启；配置哈希变化或模块更新后，开机会等待最多 60 秒自动补写；关闭后只在手动点「重新应用配置」时写入。
- **影响 / 注意**：
  - 首次安装 HMA 未初始化时不会立刻生效，UI 会显示 `hma_pending` / 待重启横幅，重启后补写。
  - HMA 通过隐藏应用列表让检测器看不到其他软件包名 / UID；UID 查询仍可能受限（例如 HMA-UID 5.0 过滤）。
  - 加入白名单的应用 / 输入法 / 商店如果在 Maple 等检测器下出现可见性交叉，应把它们加入白名单模板；不要将 root 管理器随意加入白名单，避免暴露。
  - 修复会清残留并重装模块 / 重写配置，可能清掉用户手动改过的 HMA 设置；先确认。

## 4. TEE / Keybox / PIF 项目

| 项目 | 选择 / 脚本 | 作用 | 影响与注意 |
|---|---|---|---|
| CustomMyKeymint（OMK） | `switch-tee.sh omk`、`omk-mode.sh`、`omk-pif.sh`、`omk-scoop.sh`、`omk-trust.sh`、`setup-keybox.sh` | 偏春秋 / 官方兼容；OMK 接管 keybox 与 TEE 时关闭内置 keybox / TEE；配置 Pixel 11 Pro Fold PIF 指纹、scoop、RootOfTrust 对齐本机 | OMK 与 TEESimulator-RS 只能二选一；切换后清理对方残留；必须重启，再点一次一键配置并重启；OMK 接管开启时 FENZHI 自带 keybox / TEE 更新会被关闭。 |
| TEESimulator-RS（MapleSU） | `switch-tee.sh maplesu`、`teers-config.sh`、`maplesu-tune.sh`、`pif-install.sh`、`tee-clean.sh` | 偏 Maple 兼容，带 Soter 伪装；配置 keybox、target 检测器 / 游戏、boot hide、Soter；配合 PIF（Pixel 11 Pro Fold） | 与 OMK 二选一；Soter 证书链按官方建议无需开启；首次 / 切换后需重启并配置。 |
| TEE 修复 | `tee-fix.sh` /「解决 TEE 损坏」/「TEE 修复」 | 重新部署 keybox、清理 OMK 崩溃计数、触发注入重启并自检 | 可能重启；如果 keybox 与设备不匹配或分区损坏，重启后仍失败，需要换 keybox 或检查 TEE 分区。 |
| TEE 深度诊断 | `tee-diagnose.sh` | 检查 OMK / MapleSU 安装完整性、注入、keybox、权限、冲突、属性；只读 | 不改系统；用于判断是缺模块、缺 keybox 还是冲突。 |
| TEE 清理 | `tee-clean.sh` | 清理 TEESimulator / MapleSU 残留进程、目录、配置（可选保留 keybox） | 会移除 TEE 模块配置，清理后需重装 / 重启；与 OMK 切换配合使用。 |
| 更新 keybox | `update-keybox.sh`、`check-keybox.sh`、`keybox-builtin.sh`、`keybox-vendor.sh`、`keybox-dedicated.sh` | 手动 / 云端更新；恢复内置通用 keybox；一加、小米专用 RKP keybox；专用密钥云更新开关 | 专用密钥云更新仅面向小米 / 一加解决 TEE 不可信，非相关设备不要打开；通用 / 一加 / 小米选择互斥；错误 keybox 会破坏 L1 / TEE。 |
| PIF（Play Integrity Fix） | `pif-install.sh`、`module-config.sh`、`omk-pif.sh` | Pixel 11 Pro Fold 指纹；在 TEESimulator 模式安装配置，在 OMK 模式清理旧 PIF 并由 OMK 接管 | PIF 与 OMK 的配置不要混用；`fix.sh` 在 OMK 模式下不处理外置 PIF，切换时要清理。 |
| 一加 SoterFixer | `soterfix.sh` | 安装 SoterFixer 模块并冻结 `com.tencent.soter.soterserver`，解决部分一加设备「TEE 环境不可信」 | 默认关闭；只影响 Soter 服务，不修改 keybox / PIF；关闭后模块移除但当前进程可能留到重启。 |
| 伪回锁 / Widevine L3 | WebUI 说明 / 系统回锁 | 解决 Widevine L3 / 部分检测器“未回锁”提示，让系统 / TEE 认为已回锁 | 涉及 bootloader / 系统安全状态，可能影响系统更新、支付、部分应用；需用实际回锁或伪回锁方案，按机型评估；游戏端通常不检测 Widevine。 |
| Keybox / boot 属性冲突 | `omk-mode.sh`、`omk-trust.sh`、`early-props.sh`、`boot-props.sh` | 让 attestation 的 RootOfTrust、OS 版本、补丁、deviceLocked 与本机一致 | OMK 与 MapleSU 同时存在时只按 OMK 配置；提前写 BL 属性可能卡开机；补丁月份必须与 keybox 对齐。 |

## 5. 春秋与 Maple 修复入口（模块内）

- **春秋检测项速查**：TEE、隐藏应用列表、Abnormal Environment (k)。
  - TEE 修复 / 解决 TEE 损坏 / TEE 模块切换；
  - HMA 重新应用隐藏列表配置、检查 HMA、打开 HMA；
  - 关闭 USB 调试（春秋可能查 adb / 开发者选项）；
  - 风险文件清理、KSU 残留处理（`ksu-hide.sh`、`clean-risk.sh`）；
  - 管理器隐藏特性：`manager-tune.sh` / `manager-check.sh` 打开 selinux_hide、avc_spoof、sulog 等。
- **Maple 危险项速查**：证明 / cmdline、TEE 状态、引导锁、投屏远控残留，以及 TEE 伪造模块 / Soter 异常。
  - 「TEE 修复」「仅修复环境」「解决 TEE 损坏」「重启方式」「清理投屏远控」「查看伪回锁解决方法」；
  - `clean-remote.sh` 清投屏 / 远控；`maplesu-tune.sh` 调 Soter；`teers-config.sh` 配 TEESimulator-RS；
  - 命名空间创建时间异常等两项在 Maple 中只是可疑、不影响大部分使用，可忽略。
- **vivo / iQOO 提示**：系统自带 `/apex/.../su` 与 `/odm/etc` 挂载 ID 差异可能被检测器误判，不代表环境一定异常；可先环境体检看判据；vivo 专用方案与通用方案通过检测自动分流；部分 vivo 设备需使用 vivo 改版管理器 / 专用方案。
- **临时 ROOT（KernelSU late-load）**：会导致一些检测异常；临时 root 重启失效，不推荐用于春秋，推荐 Maple；长期使用应使用持久 root 管理器。
- **MT 管理器**：检测到正式版 MT 会提示替换为共存版（`bin.mt.plus.canary`）并删除 MT2 文件夹、关闭回收站 / 备份等；不装 MT 时只清 MT2。
- **临时 root 与本模块**：FENZHI Tool 的内置临时 root 只用于临时提权与调试，模块一键配置要求 root 管理器 / root 环境；不要在临时 root 状态下承诺环境长期有效。

## 6. 维护工具与其他功能

- **维护工具**：更新 keybox、TEE 诊断、清理 TEE、TEE 模块（OMK / TEESimulator-RS 二选一）、OMK 接管、一加 SoterFixer、开机修改 Zygisk 默认配置、开机前写入 BL 属性、开机自动覆盖 HMA、重置界面。各项具体影响见上表；开关类功能切换后一般建议重启再验证。
- **小米云端锁帧**（`xiaomi-joyose.sh`）：检测到选中游戏启动时，自动清除 Joyose 与「电量与性能」的全部数据，绕过小米云端锁帧；开启后常驻监听，只对列表内游戏生效；关闭后不再清理。可能影响小米性能 / 电量统计与该游戏帧率策略。
- **设备 ID**（`device-id.sh`）：查看 / 随机重置 / 自定义 `android_id`；随机或自定义会改变设备标识，可能影响依赖 android_id 的登录、推送、广告、风控与部分文件卡密；修改前需要用户确认。
- **一键解决设备黑**（`device-black-fix.sh`）：安装 IMEI 随机修改 + Serialno 随机修改两个模块（`imei_random.zip`、`serialno_random.zip`），重启后生成新设备码；会改变设备码、可能导致隐藏卡密失效、部分软件退出登录、三方文件卡密失效；非必要不要使用；备份重要数据并知道恢复方法。
- **面具下载**：WebUI 给出 KernelSU、KernelSU-Next、SukiSU Nova、SukiSU Ultra、SakiSU、ReSukiSU、BakaSU、APatch、MiLKSU、KernelSU vivo 改版、Magisk、KSuRoot、RootMyVivo 等简介 / 链接；不内置 APK、不自动安装，通常用工具箱内置下载器或浏览器下载。
- **卡密 / 授权**：WebUI 首次使用需激活卡密；支持「试用 2 小时」、购买卡密（QQ 群 / 卡网）、登录 / 退出卡密、设备指纹查询。卡密由服务端校验；未登录 / 过期 / 试用时，安装、配置、风险清理等功能可能被拦截。**本文档的 v4.6「试用 2 小时到期自动删除模块」是另一版本文档的功能，本包 v3.0/859 是否含守卫脚本以本机实际为准。**
- **音乐 / 流畅 / 界面**：内置 Minecraft 原声 / 自定义 `bgm.sh` 导入 `/sdcard/FENZHI/` 或 Download 下的 `bgm.*`；流畅模式降低渲染；重置界面清前端状态，用于 WebUI 卡住 / 点不动。
- **日志**：UI 侧错误 / 操作由 `ui-log.sh` 写入；体检和配置输出在 `/sdcard/FENZHI/log/`；卡住时先看日志或 `ui-status.sh`。
- **WebUI 打开（v3.0 / 859 实际形态）**：模块通过自带 WebUI 或 FENZHI Tool 的隐藏环境页入口打开；若用 KernelSU / SukiSU 管理器直接打开，需要 WebView 版本 ≥120（`webview-check.sh` 可覆盖最低版本）。WebUI 与桥接的具体实现因模块版本而异，若本机没有 WebUI 入口，按 FENZHI Tool / 模块管理器提供的入口操作。

## 7. 安装与首次配置步骤（推荐）

1. 准备好持久 root（KernelSU / SukiSU / APatch / Magisk 等）与已安装的 FENZHI Tool；确认模块卡密状态。
2. 在 root 管理器刷入 `FENZHI一键隐藏-v3.0.zip`；模块会清理环境文件、准备脚本与内置包，并按当前模式写初始配置。
3. **重启手机**，等系统启动完成（首次启动可能自动配置或需要在 WebUI 点「一键配置环境」）。
4. 打开模块 WebUI / FENZHI Tool 隐藏环境页，执行「一键安装模块」（安装 Zygisk Next / TEE / HMA-OSS / PIF，可选 Tenc / 伪机型）。
5. **重启**，让新模块挂载。
6. 执行「一键配置环境」；等待完成，按提示重启；HMA 首次安装后重启，等最多 60 秒自动写入配置。
7. 用春秋 / Maple 复测：只把确实需要处理的项逐项修复；不要追求所有检测器全绿。
8. 如果需要关闭 USB 调试，确认不再需要电脑调试 / 自动化后执行「关闭 USB 调试」，并按提示重启。
9. 遇到异常按「环境体检 → 深度诊断 → 仅修复环境 / TEE 修复」顺序排查；先备份数据，不要反复刷 / 改未知属性。

## 8. 已知交互 / 限制

- OMK 与 TEESimulator-RS（MapleSU）只装一个；同时存在时只按 OMK 配置；切换后要重启再一键配置再重启。
- OMK 接管开启时会关闭 FENZHI 自带 keybox / TEE 功能；关闭后恢复新版 keybox。
- OMK 与外置 PIF 不混用：OMK 模式清理旧 PIF，TEESimulator 模式安装 / 配置 PIF。
- HMA 首次初始化 / 配置变更可能 `pending`，重启后最多等 60 秒补写；HMA-UID 5.0 过滤可能影响 UID 查询。
- 风险清理保护 PIF / RescueX 等待生效模块与 `modules_update`，但仍会删除其他列出的风险文件，执行前确认。
- Keybox 厂商专用模式互斥；专用云更新仅针对小米 / 一加；非相关设备开启可能破坏 TEE。
- 开启 BL 提前写入属性、伪机型、设备码修改、关闭 USB 调试都属于高风险或影响大的操作，必须按需、确认后使用。
- 春秋 / Maple 检测项会随检测器版本变化；本知识库是实测与静态分析经验，不代表未来所有版本的结果。



---

# 附录：toolbox.md

# FENZHI Tool 工具箱功能与使用方法

> 对象：`com.fenzhi.service`（FENZHI Tool，当前最新为 3.x，签名 AndroidDev，可覆盖同签名旧版）。它是“把手机当成开发机用”的工具箱，既是独立工具集合，也是 FENZHI 模块与 DSH 的配套入口。工具箱内许多功能依赖 root / Shizuku，具体会根据设备能力降级。

## 1. 首页与通用入口

- **底部导航**：主页 / 服务 / 功能 / 我的。
- **顶部快捷入口**：霍金纯轮椅功能（♿ 图标）、设置、退出 / 电源。轮椅按钮可直接打开「霍金纯轮椅功能」页面。
- **主页卡片**：设备信息（Xiaomi / 型号、Android 版本、是否有 ROOT）、性能测试 / FENZHI 3D测试、文件 / 终端 / 游戏入口、文件互传、一键获取临时 root（DirtyFrag 引擎）、设备信息、文件管理、下载器、ROM 下载、刷机工具等。
- **权限提示**：首页会提示存储、安装、通知等权限是否齐全，可点「去授权」；不同功能依赖不同权限。
- **更新公告**：首次打开 / 新版本可能弹更新公告，点「知道了」关闭；「不再提示」可不再显示该公告。

### 1.1 各工具的功能与影响

| 功能 | 说明 | 影响 / 注意 |
|---|---|---|
| FENZHI 3D测试 | 独立 3D 压力 / 跑分工具（`com.fenzhi.gpustress`）：极限 / 高压 / 轻量模型、分数、FPS、稳定度、光影交替、结果广播；工具箱入口自动下载安装（蓝奏云 `https://fenzhi.lanzouu.com/i9cLD4k3mlpg`，密码 `0000`）；首页卡片 / GPU 测试未安装时会自动解析下载并弹安装器 | 需要较大存储和 GPU 负载；跑分时手机会发热、耗电；自动下载链接可能随时间更新；不安装时 GPU 测试可回退旧 WebView 测试。 |
| GPU / 性能测试 | 启动 FENZHI 3D测试或旧 WebView 压力测试，支持 5 分钟档位、CPU / GPU / 内存 / 温升等展示 | 高负载、发热、耗电、可能触发温控降频；建议在散热和电量充足时进行。 |
| 一键临时 root（DirtyFrag） | 通过 RootActivity 安装 / 启动隐藏引擎 `fz.root`，用 DirtyFrag 引擎做临时提权（内核模块 late-load）；另支持 DirtyFragX 分支 | 仅适用于特定机型 / 内核，有失败与不稳定风险；重启后临时 root 失效；不能替代持久 root；部分检测器会识别临时 root；使用前了解救砖与数据风险。 |
| 文件互传 | 同一 Wi-Fi / 热点下设备间传文件，无需外网、不经外网；自动 UDP 45455 发现附近设备；支持多选文件、逐项下载 / 全选、多线程、本机文件管理（打开 / 分享 / 重命名 / 删除），保存目录 `Download/FENZHI/FileTransfer`；可浏览器访问发送端、手动输入地址 | 需要在同一局域网，路由器 AP 隔离时自动发现可能失败；发送端需要保持运行；传输文件会占用存储；只建议在可信网络使用。 |
| 文件管理 / 下载器 | 双面板文件管理（root / 本机），下载器支持多任务、可暂停；可配合 ROM、面具、工具下载 | 文件删除 / 移动可能不可恢复，重要文件先备份；root 面板能访问系统目录，误删风险高。 |
| 设备信息 | 查看机型、屏幕、电池、Android 版本、ROOT 状态等 | 只读为主；部分信息受系统权限限制。 |
| ROM 下载 / 刷机工具 | 各机型 ROM 下载入口、刷机工具说明 / 入口；具体能力按页面展示 | 刷机、清数据风险高，务必先备份并确认机型 / 包体匹配；不同机型成功率不同。 |
| 垃圾清理 | 扫描大文件（≥100MB）、APK / APKS / XAPK、视频（≥50MB）、应用缓存（≥1MB）、日志；分类筛选、手动勾选（默认不勾选）、二次确认删除；显示释放空间 | **不可恢复**；需要 root 或 Shizuku，普通权限下可能扫描为空；清缓存会清掉部分应用数据 / 登录状态（尤其用户勾选）。 |
| 工作台 | 终端式指令台：`help`、`clear`、`root`、`file`、`payload`、`junk`、`game`、`clean`、`detect`、`term`、`device`、`theme`、`settings`、`overlay fps/temp/cpu/off`、`id [random|set <16位hex>]`、`sh <命令>` 及任意 shell 命令 | 不认识命令会当 shell 执行，误操作可能删文件 / 改系统；root 通道下影响更大；`id` 修改设备标识有风险。 |
| 红包提醒 | 监听微信通知里的「红包」关键词（只提醒、不代抢），震动 + 通知 + 可选语音（TTS）；记录最近红包并可跳到微信聊天；需要通知使用权 | 只用于提醒，不自动点开 / 领取；依赖通知使用权与微信通知内容；不会读取聊天内容以外的数据。 |
| 终端 / 脚本 / 系统工具 | 终端执行 shell、运行脚本、Payload 解包、游戏助手、悬浮窗（FPS / 温度 / CPU）等 | 终端和脚本需要 root / Shizuku 或本机 sh 能力，误操作风险由命令决定；悬浮窗需要悬浮窗权限，会增加耗电。 |
| 应用设置 / 主题 / 音效 / 液态玻璃 UI | 切换主题、音效、动画、背景、快捷设置等 | 只影响工具箱界面；部分动画可能影响低端机流畅度。 |

### 1.2 游戏助手 / 清理

- 游戏清理可一键跳转游戏助手，清理《三角洲行动》《暗区突围》数据（与应用清理一致）；也可通过工作台 `clean` / `game` 进入。
- 深度风险清理 / 环境清理提示到模块 WebUI 执行（工具箱不代替模块清理系统风险项）。
- 修改机型、设备 ID、临时 root、关闭 USB 等系统类功能会影响游戏风控与检测器，使用前先理解后果。

### 1.3 权限与安装

- 工具箱声明并使用 root / Shizuku / 无障碍 / 安装未知应用 / 存储 / 通知等权限；安装新版本需相同签名（AndroidDev），不同签名会冲突。
- 许多高级功能依赖 root 或 Shizuku；没有特权时可能只显示提示或空结果，不要误以为是功能坏了。
- 工具箱内 `FENZHI Tool` 更新公告、签名恢复等与版本相关；本定制版签名固定为 AndroidDev，包名 `com.fenzhi.service`。

## 2. 霍金纯轮椅功能页

入口：首页右上角 ♿ 按钮。页面包含「未开智功能」「我是野人」「轮椅没有手脚一键配置环境」等区块，以及最底部「居然还不会？让AI自动来选」。

### 2.1 未开智功能

- 图标 🤪，右上角「开启 / 我是野人」。
- 开启后，工具箱中任意可点击控件、卡片、选项被点击时，会用内置的 88 段中文语音（预生成 mp3，不依赖系统 TTS，失败时退回系统 TTS）或文字 Toast 用大白话解释；进入页面会播报页面名。
- 默认关闭，版本升级后会自动重置为关闭；如需关闭请手动关闭或升级。
- 影响：会频繁播放语音与弹 Toast，可能打扰他人；可在安静环境关闭。

### 2.2 我是野人

- 一键启动桌面豆包：优先包名 `com.larus.nova`，兜底 `com.bytedance.doubao`；未安装时提示「没有安装豆包，先装一个豆包再来当野人。」。
- 只负责启动豆包，不修改豆包内部数据；豆包是否需要登录 / 网络由用户自己负责。

### 2.3 「轮椅没有手脚一键配置环境」

按钮「开始一键配置环境」使用 root 脚本自动完成等价的一键环境配置（不需要在模块 WebUI 逐页点击）：

1. root 开启工具箱自己的无障碍服务（用于显示运行中的悬浮窗 / 运行状态）；
2. 检测 root 与管理器（KernelSU / SukiSU / Magisk 等）；
3. 在 `/sdcard/Download` 查找 FENZHI 模块 ZIP，通过 `ksud` / `magisk` 等安装；
4. 软重启并等待用户解锁（不破解、不自动输入密码）；
5. 运行 `reinstall.sh` 安装环境模块；
6. 软重启、等待解锁；
7. 运行 `configure.sh` 配置环境；
8. 运行 `disable-adb-dev.sh` 关闭 USB 调试与开发者选项（按实现）；
9. 软重启、等待解锁；
10. 显示完成弹窗。

- 前置校验：先检查 root，再检查模块是否安装，再检查模块卡密登录状态；缺 root / 模块 / 卡密分别会提示并中止。
- 风险：会自动重启多次、安装模块、关闭 USB 调试、清 / 改系统文件；必须确保知道如何救砖 / 恢复系统，不要在主力机未备份时使用。
- 软重启等待解锁依赖系统重新绑定无障碍；未在真机上对整条链路完成验收；遇到锁屏只等待用户解锁。
- 与模块 WebUI 的一键配置结果等价，但不会逐页点击 UI；适用版本以当前模块脚本为准。

### 2.4 「居然还不会？让AI自动来选」（DSH 自动安装 / 自动配置）

- **若未检测到 FENZHI DSH（`com.fenzhi.dsh`）**：自动从蓝奏云文件夹 `https://fenzhi.lanzouu.com/b01gikg2uf`（提取码 `apj4`）下载三个分卷 `part1_FENZHI-DSH-2.1.0-arm64.zip`、`part2_...`、`part3_...`，同时下载到临时文件，按顺序合并成一个 ZIP，解压出 FENZHI DSH APK，再打开系统安装器。
  - 当前实现：先读取文件夹列表，再解析每个分卷的下载页，通过 WebView 完成蓝奏云 CDN 人机验证取得真实下载地址，三个分卷同时下载，进度合并显示；合并 / 解压后校验 APK 包名必须是 `com.fenzhi.dsh`。
  - 安装系统会要求用户确认；需要 `REQUEST_INSTALL_PACKAGES`（未知来源安装）权限，工具箱会先检查并跳转授权页；系统可能因频繁安装显示风险验证。
- **若已检测到 FENZHI DSH**：
  1. 尝试通过 root / Shizuku 给 DSH 授予需要的权限：相机、麦克风、日历、通知、位置（含后台）、存储 / 所有文件访问、悬浮窗、通知使用权、无障碍服务（`PhoneA11yService`）、使用情况访问、安装未知应用、写入安全设置、电池优化白名单、后台运行 / 自启动等；并尝试在 Magisk / APatch 中为 DSH 授予 root（KernelSU / SukiSU 无命令行授权接口，需手动在 root 管理器给 DSH 授权）。
  2. 授予自启动 / 后台运行：`appops set ... 10008 allow`（小米 / HyperOS 等 OPMode）或等效的 `RUN_ANY_IN_BACKGROUND`、`deviceidle whitelist`；若系统不支持会自动跳过。
  3. 通过 Android 分享（`ACTION_SEND` 文本）给 DSH 发送自动配置指令；DSH 新版会识别标记 `__FENZHI_AUTO_CONFIG__` 并自动开始新对话，加载 `fenzhi-knowledge` 知识库，按自动配置流程操作。
- 影响：授予权限较多（尤其无障碍、所有文件访问、root、自启动）会明显扩大 DSH 的能力与隐私范围；只在用户明确点击时执行；root / 厂商系统差异可能导致部分授权失败，届时按提示手动在系统设置页开启。无 root 时工具会提示并以现有权限继续，不能保证自动配置完全成功。
- 自启动 / 后台：小米等系统需要允许自启动、关闭电池优化、最近任务加锁，否则重启后引擎可能被系统停止；这些设置会影响耗电。

## 3. 文件互传与 FENZHI 3D测试注意

- 文件互传默认保存在 `Download/FENZHI/FileTransfer`；发送端和接收端需同一网络；多设备 / 多文件时等待全部下载完成再退出。
- FENZHI 3D测试安装包由 GpuLink 从蓝奏云解析下载到应用缓存，系统安装器的“未知应用安装”权限由工具箱申请；链接过期后需要更新 toolbox 的分享地址 / 密码。
- 工具箱自身更新会检查签名；旧版本跨签名升级可能丢失设置 / 数据，签名不同请先备份或卸载旧版（会丢数据）。

## 4. 常见问题

- 问：点「一键配置环境」提示卡密未登录？答：先到模块 WebUI 的卡密页登录 / 购买正式卡密；试用状态按模块规则可能受限制。
- 问：DSH 点击后没自动发消息？答：确认 DSH 是新版（包含 `fenzhi-knowledge` 和自动发送支持），并已授予通知 / 无障碍 / 自启动；查看 DSH 是否在前台、是否被系统杀后台；首次可能需要手动点一次发送。
- 问：`我是野人` 打不开豆包？答：安装包名 `com.larus.nova` 或 `com.bytedance.doubao` 的豆包 App，并确保未被系统禁用。
- 问：工具箱提示权限不全？答：到首页「去授权」逐项开启存储、安装、通知、悬浮窗等；无障碍 / 自启动需在系统设置里手动确认。
- 问：设备没有 root 能用吗？答：文件互传、设备信息、部分界面功能可以；临时 root 取决于机型漏洞；模块配置、关闭 USB、清理系统文件、自动配置环境需要 root / Shizuku。



---

# 附录：detectors.md

# 春秋 / Maple 检测与处理

本页整理环境检测器「春秋」与「Maple」的检测面、常见修复入口、两者取舍和注意事项。检测器会更新，以下为当前文档与实测经验；具体到某台设备以最新检测结果和模块脚本为准。

## 1. 春秋（春秋 Native Check 4.6.x，包名 `com.chunqiunativecheck`）

### 1.1 检测面（静态拆分与实测整理）

- dex 内约 33 个检测函数，类型包括：
  - Zygisk：总体特征、匿名 ELF 映射、已加载 ELF、线程栈标记、`/system` 与 `/data` 节点。
  - Mount / 挂载：mountinfo 异常、挂载一致性、不一致挂载、挂载绕过、mountinfo 与 statfs 不一致、两次读取差异、`/system` 或 `/data` 额外挂载。
  - SELinux：访问探针异常、AVC 审计异常、状态通道异常、属性上下文 / `property_info` 异常。
  - Hook / 注入：LSPosed 特征、odex/vdex 指纹、恶意 hook、so 篡改、native bridge、syscall 跳板。
  - Root / 进程：su/ksud 等提权进程、当前应用 root 域痕迹、zygote 环境变量、补充组异常、seccomp ppid 异常、ptrace。
  - 环境 / 设备 / 属性：设备篡改、环境异常、模拟器 / 云机 / 多开、属性布局 / 属性空洞、内存 argv / framework odex、高风险应用（`QUERY_ALL_PACKAGES`）。
  - 密钥 / 引导：TEE 证书链、bootloader / 回锁 / 系统完整性等。
- native 直接读取 `/proc/self/maps`、`mountinfo`、`mounts`、`cmdline`、`attr/current`、`/proc/1/mem`、`/dev/__properties__`、`/data/adb`、`/debug_ramdisk`、system/vendor 的 `*_property_contexts`、`app_process` 等，并搜索 `magisk`、`kernelsu`、`apatch`、`zygisk`、`lsposed`、`u:r:apatch:s0` 等字符串；带 VM 壳，不能只靠改名 / 静态改包。
- 结论：属性伪装只是检测面的一小部分，大头是挂载视图、内存映射、SELinux 探针、TEE 证书链。

### 1.2 模块提供的处理

- 春秋检测项速查：TEE、隐藏应用列表、Abnormal Environment (k)。
- TEE 修复 / 解决 TEE 损坏；HMA 重新应用隐藏列表；检查 / 打开 HMA；关闭 USB 调试；风险文件清理；KSU 残留处理。
- 管理器隐藏特性：隐藏 SELinux 修改、AVC 日志伪装、隐藏可疑挂载、sulog 等（`manager-tune.sh` / `ksu-hide.sh`）。
- HMA 隐藏应用列表：372 条 scope 与白名单，隐藏 Root 管理器 / MT / 外挂等包名；官方 / 游戏通常不能越过 HMA 的包名隐藏（但 UID 查询可能仍受限）。
- 不能通过模块消除的项：部分 Widevine L3 / 伪回锁相关项需回锁 / 伪回锁方案；命名空间创建时间异常等属于 Maple 可疑项，不一定影响使用。

## 2. Maple（Maple 检测器）

### 2.1 常见危险 / 可疑项

- 证明 / cmdline、TEE 状态、引导锁状态、投屏远控组件残留；TEE 伪装模块 / Soter 异常；命名空间创建时间异常等。
- 历史实测：`fgetpriority` 相关改动会同时被春秋与 Maple 命中；v691 后已移除，避免为了隐藏 HMA 任务 UID 而触发更强检测（旧 HMA 任务 UID 项可能重现，但比稳定命中 fgetpriority 好）。
- HMA 的 UID 过滤可能影响部分查询；QQ 白名单只影响 QQ，不影响 Maple / 春秋等其他作用域。
- `Maple` 对 HMA-OSS 任务 UID 的检测可通过 HMA 配置与隐藏 / 白名单调整，但需以实测为准，不要盲目加入 root 管理器到白名单。

### 2.2 模块提供的处理

- 「TEE 修复」「仅修复环境」「解决 TEE 损坏」「重启方式」「清理投屏远控」「查看伪回锁解决方法」。
- 清理投屏 / 远控残留：`clean-remote.sh`。
- TEE 模块选择器：OMK（春秋兼容，官方推荐解决 TEE 伪造）与 TEESimulator-RS（MapleSU，带 Soter，偏 Maple）；二选一，切换后重启 → 再一键配置环境 → 再重启。
- 一加 SoterFixer：解决部分一加「TEE 环境不可信」；只冻结 `com.tencent.soter.soterserver`，不修改 keybox / PIF。
- 临时 root 不推荐用于春秋、推荐用于 Maple；临时 root 重启失效，建议持久 root 管理器。

## 3. 检测器与游戏风控的区别（重点）

- 环境检测软件（春秋、Maple 等）与游戏的检测项并不相同：检测器全红时游戏可能不加密、不风险；检测器全绿时游戏也可能加密、封号。
- 环境检测软件多用于生活 / 金融类 App 的安全检测；很多检测项（TEE、支付环境、Key、部分尚未公开检测点）与游戏无关。
- 不要为了追求检测器全绿无限增加系统修改项：修改越多，系统被破坏与功耗问题越多，对游戏也不一定有帮助。
- 游戏的加密 / 封号 / 观察期 / 人脸 / 追封原因见 `environment-notes.md`；行为数据异常与后台行为往往比环境检测项更重要。

## 4. 春秋 / Maple 常见问题处理顺序

1. **先看检测器具体项**：不要只看红绿数量；用 `status.sh` / 环境体检、TEE 深度诊断确认判据。
2. **确认 root 与环境模块状态**：Zygisk Next、TEE 模块、HMA、PIF 是否已安装并重启挂载；HMA 是否还在 pending。
3. **TEE 异常**：按诊断结果选择 TEE 修复 / 解决 TEE 损坏 / 切换 TEE 模块；切换后必须重启，再一键配置，再重启。
4. **隐藏应用列表异常**：重新应用 HMA 配置、检查 HMA 模块工作状态、授权读取应用列表、重启等待补写；检查白名单与作用域。
5. **Abnormal Environment (k) / KSU 残留**：用 `clean-risk.sh`、`ksu-hide.sh`、`manager-tune.sh`、`check-env.sh`；检查管理器 / 检测器版本与已知误报。
6. **投屏 / 远控**：用 `clean-remote.sh` 清理残留。
7. **引导锁 / Widevine / 伪回锁**：按 WebUI 说明使用伪回锁方案；游戏端通常不检测 Widevine L3，非必要不折腾回锁。
8. **vivo / iQOO 误报**：`/apex/.../su` 与 `/odm/etc` 挂载 ID 差异会误判；先看环境体检判据，使用 vivo 专用方案，勿盲目删系统文件。
9. **还异常**：按模块「仅修复环境」；仍不通过则记录日志、重启后再测，避免多次重复刷写。严重时按「重新刷入 / 恢复」流程处理。

## 5. 春秋风险应用与 KSU 残留（要点）

- 春秋 / Maple 可能扫到 MT 管理器正式版、LSPosed、root 管理器等；用 HMA 隐藏应用列表、MT 共存版、模块的管理器隐藏配置处理。
- KernelSU / SukiSU 的 `ksud`、`su`、隐藏 SELinux / AVC 相关特性属于敏感项；可用管理器开关与模块脚本尽量隐藏，但不同管理器版本差异大，无法保证每项。
- 不要删除系统自带 `/apex/.../su` 与 `/odm/etc` 等文件来“消项”，会造成系统损坏 / 无法开机；vivo 误报按提示忽略或使用专用方案。
- 检测器升级后，旧修法可能失效；先复测再修改，不要同时叠加多个隐藏模块。

## 6. 官方 / 社区资料链接

- **春秋检测项解决方案（官方维护文档仓库）**：<https://github.com/mingzun09/Chunqiu-Detector-Problem-solution>
  - 在线版：<https://mingzun09.github.io/Chunqiu-Detector-Problem-solution/>
  - 核对版本 4.6.6（79），更新 2026-12-12；检测项会随版本更新，文档可能滞后 / 修订。
- **Maple 检测项解决方案（官方维护文档仓库）**：<https://github.com/FengQiuFQ/Maple_Detector_Problem_Solution>
  - 中文正文：`answer_zh.md`；文档标注核对 2.6.0，最后更新 2026-11-18（文档自述已停止维护更新）。
- **HMA-OSS 官方仓库**：<https://github.com/frknkrc44/HMA-OSS>（最新官方版 oss-179，2026-12-11）。
- **HMA UID Fake（社区内核补充模块，非官方）**：<https://github.com/Mobilelegends74/hma-uidfake>；另见搜索结果中的 `xulao0830/uidfake` / `KodateMitsuru/hma-uidfake`（仓库可能改名或移除，使用前核对当前地址与风险）。
- 上述是环境检测器与项目的公开资料，仅作排查参考；涉及刷机、root、修改系统 / TEE / keybox 的操作风险自担。

## 7. 2026-12 实测问题与处理（对应最新截图）

### 7.1 春秋 4.6.7「隐藏应用列表生效 (2)」

官方方案要点（见上方春秋文档）：
1. 更新 HMA / HMA-OSS 到最新官方版本（不要停在旧版 / 非官方 UID 分支）；
2. 关闭对春秋检测的「伪装安装来源」（HMA 应用管理 → 春秋检测 → 伪装安装来源关闭）；
3. 文档还提到 fgetpriority / HMA UID Fake 与隐藏应用列表生效的处理链接，按当前版本实际检测项取舍；不要同时叠加互斥的 UID 过滤 / fgetpriority 模块。

FENZHI 模块 v3.0（versionCode 861 起）已把内置 HMA 换为官方 **HMA-OSS oss-179** 与官方管理器，HMA 配置关闭 `uidFilterEnabled`、`forceMountData`，并把所有作用域的 `hideInstallationSource` 设为 false；旧 UID 5.0 定制版在「一键配置环境」中会自动替换为官方版。更新模块后执行一次「一键配置环境」并重启，再复测春秋。

### 7.2 Maple「检测到 HMA-OSS 类模块正在工作（task_uids 与包名/进程状态不符）」

Maple 的 `task_state: HIT` / `task_task_uids` 证据是因为旧 HMA UID 5.0 定制版改写了 UID 查询 / 任务 UID 映射。用官方 **HMA-OSS oss-179** 取代 UID 定制版、关闭 UID 过滤后重启复测；不要同时保留两个 HMA 管理器或两个 HMA 模块。若 Maple 仍显示旧类模块，检查是否有历史残留的 HMA UID 模块 / 管理器并卸载后再安装官方版。

### 7.3 Maple「挂载异常修改」「挂载视图漂移检测」（如 `/mnt/appfuse/10244_8`）

- Maple 文档说明：运行期挂载变化通常是**模块在应用运行中重新挂载 / 卸载**导致；把模块挂载提前到启动早期（`post-fs-data`）或使用 Zygisk「仅还原挂载」策略。若为系统自身在开机阶段挂载（外置存储、投屏、AppFuse 等），**开机后等 20 秒～5 分钟再测**。
- AppFuse / `/mnt/appfuse/*` 是 Android 运行期创建的文件系统挂载，先在开机稳定后复测，不要直接当成 HMA 问题。
- FENZHI 已在 HMA 配置中关闭 `forceMountData`；若仍命中，检查是否叠加 PathMask / SusFS / 其它挂载类模块或元模块隐藏挂载功能，只保留一套，必要时换用 Zygisk「仅还原挂载」或更换元模块后重启复测。官方也提醒不能只凭单一计数判断。

### 7.4 Maple「Widevine 设备 ID 读取」「Widevine 与 TEE 交叉验证」「RKP 证书不可信」

- Widevine **L3 本身不是异常**，只有与声明 / TEE 结果矛盾时才判定；恢复官方 DRM / TEE / 完整固件是文档给出的方案。这些条目在截图里属于「可疑」而不是严重危险。
- RKP 证据 `vb_state=orange` / `provisioning_verified_boot_state: orange` 表示启动链的验证启动状态为橙色（解锁 / 未回锁链），不是靠改 HMA 能解决的；需要真正回锁 / 正确的 keybox / 伪回锁方案，风险高且可能影响支付 / 系统更新。游戏风控通常不以此为主；不建议为追求“全绿”反复更换 keybox 或回锁，优先保证系统稳定。
- StrongBox / Knox 等只读能力 / 历史 e-fuse 项不能通过模块伪装成“全新设备”，不要承诺消除。

## 8. 无法通过常规模块解决的异常项（不要乱折腾）

以下项目要么依赖 root 管理器 / 内核 / 官方固件 / 启动状态，要么属于误报 / 可疑项；FENZHI 模块或 HMA 配置通常**不能安全消除**。DSH 遇到时应直接说明“知识库中此项无法通过模块解决/不建议处理”，不要承诺全绿、不要建议反复换 keybox / 回锁 / 刷机：

1. **Abnormal Environment(k) /（K）**
   - 春秋官方文档给的办法只有：**更新到最新 CI 管理器**。
   - 仍存在时多与 root 管理器、内核、ROM 或运行时状态有关，模块 / HMA 不能保证消除。
   - 如果只有这一项、游戏和日常使用正常，建议先忽略并等待管理器 / 检测器更新；不要为此反复清数据或刷机。
2. **Widevine 设备 ID 读取 / Widevine 与 TEE 交叉验证**
   - Maple 官方说明：Widevine 为 L3 本身不是异常；只有与声明 / TEE 结果矛盾时才判定。
   - 官方解决方向是恢复官方 DRM、TEE 与完整固件；不建议通过改 DRM / keybox / 回锁来“消除”可疑项。
   - 截图里这两项通常是「可疑」，不建议为了全绿去折腾；游戏风控通常不以 Widevine 为主要判据。
3. **RKP 证书不可信（vb_state=orange / provisioning_verified_boot_state=orange）**
   - 来自当前启动链 / 认证状态，不是 HMA 配置能解决的；需要真正回锁、正确 keybox 或伪回锁方案，风险高且可能影响支付 / 系统更新 / 部分应用。
   - 通常只是「可疑」项；除非有明确业务需求，建议忽略，不要反复更换 keybox 或改认证状态。
4. **命名空间创建时间异常 / 隐藏框架挂载源 / 挂载视图漂移**
   - 官方说明运行期挂载变化常来自系统 AppFuse、开机阶段挂载或隐藏模块在进程中重建挂载视图；先开机等待 20 秒～5 分钟复测。
   - 仍命中时需要移除 / 更换隐藏挂载模块、使用 Zygisk「仅还原挂载」或更换元模块；FENZHI 只能关闭 HMA 的 `forceMountData` 等自身原因，不能保证消除系统 / 其他模块造成的挂载漂移。
5. **StrongBox / Knox Warranty / 历史 e-fuse / 异常时延与官方未公开检测点**
   - StrongBox 只读能力声明、Knox warranty 是历史 e-fuse 状态，通常不可逆；模块不能把设备伪装成“全新硬件”。
   - 时延、页驻留、官方未公开检测点属于检测器实现细节，改配置不一定有效；建议更新管理器 / 检测器、保持环境简洁、只保留必要模块。
6. **部分内核级 / 管理器残留、TEE 不可用等**
   - 需要更新到最新 CI 的管理器 / 内核，或恢复同版本官方完整固件；FENZHI 模块无法绕过硬件 / 内核问题。
   - 若用户坚持要处理，先说明可能风险与不可逆性，让用户自行决定；不要自动修改设备 ID、回锁、keybox、分区或清数据。

> DSH 的回答口径：先判定是否属于以上“无法通过模块解决/不建议处理”项；是的话直接说明并给出可忽略条件；知识库没有覆盖时，再使用本机工具信息、官方 GitHub 文档或一般知识补充，并标明不确定性。




---

# 附录：environment-notes.md

# 环境注意事项及各项解释（用户提供的原文）

> 来源：`C:\Users\FENZHI\Downloads\环境的注意事项及各项解释.txt`。以下保留原文内容，仅作为环境风险与问题解答知识；其中涉及游戏风控与检测器的经验总结，版本与环境变化后可能不同。

过完环境的注意事项，以及各种问题的解答，有疏漏的可以私信
 
一、登录账号以及出现加密的解决方法:
 
  1.环境过完后上号以及运行游戏的方法:
    游戏上没有账号登录的情况下→重启设备→运行科技→清空后台→保证后台绝对干净→登陆没有加密过的账号→正常游戏

  2.出现加密的解决方法（没有出现封号的情况下）:
    ①退出当前登录账号→重启设备→登录新的没有加密的账号
    ②检查自己的后台是否干净，是否存在隐藏进程，将其找到并清理干净。
    ③检测自己的项目，部分项目会导致对局内出现加密，尝试更换项目。（如白鸽、enen会导致部分用户加密）
    ④检查模块，除原本安装的环境以外的模块，有许多也会导致加密，找到并将其删除，或者重新过一遍环境。
    ⑤检查上游戏之前是否运行过，特征或动敏感权限的sh或软件，有的话重启设备，并且不要碰那些软件，最好删除（比如许多的检测软件）
    ⑥删除游戏，重新下载（清理掉那些，不知名注入文件）
    
二、导致加密、封号、观察期、人脸的各种原因:

  1.加密的原因:
    ①对局内出现非正常敌对玩家击杀死亡（只要不是被敌人正常打死，基本都会出现加密，里面包括直接退出对局）
    ②非正常游戏对局行为以及数据（比如卡出生点、多次隔墙人或物资、多次断连、多次开关切换WiFi、启动了VPN、短时间收集高价值物资过多、敌人未和信息暴露视野多次使用技能探测或伤害到等等）
    ③后台没有清干净（比如后台挂着其他软件，比如MT管理器、科技软件、电报、VPN、片等等。检测较强的时候快手，抖音也会导致加密）
    ④行为数据异常（比如短时间内多次击杀，短时间内爆头率过高，短时间内造成的伤害过多、隔墙看人瞄人、没漏信息造成伤害、探取位置、或其他技能对敌人上加buff、命中率过高、撤离率过高、单局收益过高、短期内总收益过高、隔墙瞄红、未漏信息标点、来回切换后台、网络时好时坏‘概率小’等等）
    ⑤设备没有清理干净（比如设备里面有MT2文件夹、名字带有“外挂”字样的文件或文件夹、init.boot.img、boot.img、被面具修补过的镜像、面具安装包、MT安装包等。软件方面有MT管理器、Lsp版本应用隐藏列表、热门环境检测软件momo、牛头等等。应用隐藏列表没有隐藏面具、科技等非正常生活软件。换号之前没有退出登录，然后重启设备、封过三天及其以上没有进行线刷。登陆过正在封禁三天及以上的账号等等）
    ⑥有特征进程（上游戏之前使用过各种环境检测软件、sh，装了某些模块例如防下发模块、调度模块，修改过系统部分敏感分区）
    ⑦账号或设备被强标记（账号被封过3天及其以上次数过多，会导致该账号持续加密，无限续杯等，当前设备被封过三天及其以上次数过多，会导致不管什么账号上到该设备直接加密，或延时加密）
    ⑧游戏文件异常（使用过美化包、改文件、内存功能等等）
    ⑨内核或驱动进程原因（例如白鸽、enen会导致部分人局内加密）
    ⑩切换账号过于频繁（切换账号太多次，使用数据号等）
    ①①吃举报了（基本举报就加密，没啥说的）
    ①②高风险设备（比如小米8系列、Y700系列、一加系列等）
    
  2.观察期的原因
    ①短时间内多次切换或登录账号（一天内单设备多次登录或切换账号，很大概率会导致）
    ②异地登录（不同网络IP地方登录账号）
    ③短时间内举报吃太多（24小时内吃了三个以上举报）
    ④账号强标（没啥说的，封太多了，强标了）
    ⑤设备强标（一样没啥说，封太多了，强标了）
    ⑥短时间内游戏货币使用异常（比如短时间内哈弗币、收益过多，或消费过多，三角币、三角劵获取、消费数量过多）
    ⑦被队友举报非本人
    ⑧行为数据异常（比如代打、护航，比如一个0.1kd的玩家突然能够杀三个，四个甚至更多，与平常游戏数据不匹配也会）
    ⑨后台行为异常（如挂VPN、来回切换后台、使用非正常生活软件、刷视频‘不要问为啥刷视频也不行，测出来的’、来回修改系统设置）
    ⑩信息异常（在语音中说外挂、科技、透视、自瞄‘、账号、广告等字眼，打字也一样）
    ①①账号风险排除（太久不上的账号，新账号，同一个身份证、手机号、ip注册的多账号，收益突然很高的账号都有很大概率）
    ①②高风险设备（比如小米8系列、Y700系列、一加系列等）
    ①③环境高风险（让游戏检测到可执行su‘就是给游戏里root权限，应该没有傻逼这样干’，直接性检测到开放bl锁‘一个ts模块就解决了’只有这两项，没有别的）
    ①④坐挂车
    
  3.人脸原因:
    ①短时间内多次切换或登录账号（一天内单设备多次登录或切换账号，很大概率会导致）
    ②异地登录（不同网络IP地方登录账号）
    ③被队友举报非本人
    ④设备强标（一样没啥说，封太多了，强标了）
    ⑤行为数据异常（比如代打、护航，比如一个0.1kd的玩家突然能够杀三个，四个甚至更多，与平常游戏数据不匹配也会）
    ⑥短时间内游戏货币使用异常（比如短时间内哈弗币、收益过多，或消费过多，三角币、三角劵获取、消费数量过多）
    ⑦账号风险排除（太久不上的账号，新账号，同一个身份证、手机号、ip注册的多账号，收益突然很高的账号都有很大概率）
    ⑧后台挂有VPN
    ⑨坐挂车
    
  4.协议问题
    ①面具和驱动问题（更换面具或者更换项目或者等外挂做的更新驱动）
    ②利用游戏bug刷货币，搞第三方平台交易，传播通讯禁止和违法信息
    ③坐挂车
  
  5.行为:
  #一般表现为:封禁1/3天，使用第三方辅助工具软件，破坏游戏公平性。1/3/7/30天，行为数据异常。
    ①代打、护航，（比如一个0.1kd的玩家突然能够杀三个，四个甚至更多，与平常游戏数据不匹配也会）
    ②吃举报了（举报吃多了，没啥说的）
    ③隔墙瞄人，标点，信息爆点，无信息技能探测、伤害、探点等
    ④短时间内多次击杀，短时间内爆头率过高，短时间内造成的伤害过多，命中率过高
    ⑤单日收益与其他时间的日均收益高出很多
    ⑥撤离率过高
    ⑦异常死亡数过多
  6.三方
  #一般表现为:修改游戏代码或数据，7/30天使用第三方辅助工具软件
    ①修改游戏文件（比如直装、内存功能、改文件、防下发模块、改游戏调度模块、全防、清理文件等）
    ②网络数据异常（子追、VPN、网络波动过大、全图伪位移等）
    ③内核或驱动原因（用垃圾项目，没啥好说的）
    
  7.十年
    ①多次封号，封号次数太多了，判断你基本是挂狗无疑了直接封了
    ②证据确凿，你的外挂被检测到了，直接确认你就是个挂狗，直接封了
    ③人工投票，票够直接判定你是挂狗，直接封了。
   
  8.追封
  ＃一般表现为上号直接3/7/30天
    ①吃到多个后，异常游戏数据、文件数据、无法直接判定，把整个在线的游戏对局数据上传至服务器进行二次检测，检测到异常之后封号。
    ②人工审核，票数居中，无法判定，一般会给7/30天
  
三、环境检测软件以及其检测项的解释

  1.环境检测软件
    ①游戏的检测和很多检测软件是并不相同的（有的时候检测软件全红，三角洲依然不加密，不风险，有的时候检测软件全绿，三角洲该加密还是加密，该封号还是封号。比如春秋检测，很多人认为春秋全绿才是完美环境、打游戏的环境，但结果还是该加密还是加密，该风险还是风险。所以完全没有必要追求所谓的检测软件全绿，过多了对系统修改项反而更多，对手机功耗也不友好）
    ②环境检测软件大多是用来给生活软件，金融软件，保证交易，机密环境安全的检测软件，用来解决root后这些软件使用不了的问题的。
    
  2.检测项
    ①检测软件的检测项，大多对游戏是没有用的（有很多的检测仅仅是对手机的损坏和漏洞的一些检测，很多的检测项对软件的使用和影响完全没有，和游戏对应的检测项就更少了）
    ②TEE （很多人把这个检测项看的很重要，这个检测项是针对手机的支付环境、指纹的一项检测，只有支付程序和金融程序会对这个进行一些检测，对游戏可以说毫无影响）
    ③高风险应用、高风险包名（配置一下应用隐藏列表就好、完全没啥难度，检测软件一般会通过越权绕过的方式检测到这些软件，但是游戏并不会，配置完隐藏应用列表，游戏压根就检测不了其他软件包名）
    ④暂未公开检测点、key （暂未公开检测点，这玩意厂商都没公开，游戏厂商怎么可能拿去当检测？就算是不开没有解bl锁，没有刷过机，单单改一些设置也可能会爆这些。还有Key、密钥之类的，给金融用的，对游戏压根就没任何影响)

 
  
   
    
     
      
 上面这些都是针对过完FENZHI环境之后遇到的问题的解答。
  结论是由日常使用的经验和上百个账号测试出来的结果总结出来的，可能存在一些差异。
    


---

# 附录：usage.md

# 使用流程与自动配置

## 1. 常见使用顺序（新设备 / 重新过环境）

1. 准备持久 root 管理器（KernelSU / SukiSU / APatch / Magisk 等；按机型选择）和 FENZHI Tool。
2. 安装 / 更新 **FENZHI Tool 3.x**（工具箱）与 **FENZHI DSH 2.1.0+**（如需要 DSH 自动配置与知识库）。
3. 在 root 管理器刷入 **FENZHI 一键隐藏 v3.0**（`FENZHI一键隐藏-v3.0.zip`，模块 id `fz_cqhide`）；装好后重启。
4. 打开模块 WebUI / 工具箱隐藏环境入口，登录 / 激活模块卡密。
5. 点「一键安装模块」安装 Zygisk Next / TEE / HMA-OSS / PIF（按需要选择标准版 / 游戏版、旧 / 新 Tenc、伪机型）；完成后重启。
6. 点「一键配置环境」；按提示等待 / 重启；首次 HMA 安装重启后等待最多 60 秒补写。
7. 用春秋 / Maple 复测，只处理确实异常且与使用有关的项；不要追求所有检测器全绿。
8. 需要时再关闭 USB 调试 / 开发者选项（执行前确保不再需要 ADB / 电脑调试）。
9. 需要 DSH 时，在工具箱轮椅页点「居然还不会？让AI自动来选」：未装 DSH 时自动下载安装；已装 DSH 时尝试授权、开启无障碍 / 自启动并让 DSH 自动配置环境。

## 2. 工具箱按钮「居然还不会？让AI自动来选」完整行为

### 2.1 未安装 DSH

- 网盘：`https://fenzhi.lanzouu.com/b01gikg2uf`，提取码 `apj4`。
- 工具箱读取文件夹，找到 3 个分卷（文件名以 `part1_`、`part2_`、`part3_` 开头，`.zip` 结尾）；依次解析下载页，使用 WebView 完成蓝奏云 CDN 人机验证，同时下载三个分卷到缓存临时文件，按 part1 → part2 → part3 顺序合并成 ZIP，解压并校验 APK 包名 `com.fenzhi.dsh`，然后打开系统安装器。
- 需要工具箱已获「安装未知应用 / REQUEST_INSTALL_PACKAGES」权限；系统会要求最终确认安装；如果系统提示频繁安装风险验证，按系统提示操作。
- 网盘地址、密码、文件名若后续更新，需要同步更新工具箱 FenzhiDshInstaller；直接替换网盘上的同名分卷即可继续使用。

### 2.2 已安装 DSH

工具箱会尝试自动做以下事情（需要 root / Shizuku；不同系统可能部分失败）：

1. **授予 DSH 权限**：
   - 普通 / 危险权限：相机、麦克风、日历、通知（Android 13+ POST_NOTIFICATIONS）、精确定位 / 粗略定位 / 后台定位、读取 / 写入外部存储、读取媒体（系统支持时）、访问通知等。
   - 特殊权限 / AppOps：使用情况访问（PACKAGE_USAGE_STATS / GET_USAGE_STATS）、悬浮窗（SYSTEM_ALERT_WINDOW）、所有文件访问（MANAGE_EXTERNAL_STORAGE）、安装未知应用（REQUEST_INSTALL_PACKAGES）、写入安全设置（WRITE_SECURE_SETTINGS）、忽略电池优化 / 电池白名单、后台运行（RUN_ANY_IN_BACKGROUND）、Shizuku 权限（如系统支持）。
   - 无障碍服务：`com.fenzhi.dsh/io.github.ccch1mneyyy.dsh_app.phone.a11y.PhoneA11yService` 写入 `enabled_accessibility_services`，并打开 `accessibility_enabled`。
   - 通知使用权：启用 / 加入 `com.fenzhi.dsh/io.github.ccch1mneyyy.dsh_app.companion.NoticeListener`（如果系统允许）。
   - 自启动 / 防重启后停止：MIUI / HyperOS 等的 `appops 10008`（OP_AUTO_START）允许、`deviceidle whitelist` 电池优化白名单、`RUN_ANY_IN_BACKGROUND` 等；部分厂商仍需用户手动在系统设置允许自启动。
2. **授予 DSH root**：工具箱会尝试在 Magisk / APatch 配置中授权 `com.fenzhi.dsh`；KernelSU / SukiSU 没有安全命令行接口，需要用户在 root 管理器超级用户页手动给 DSH 授权；否则 DSH 只能做无需 root 的检查，不能改模块 / 系统。
3. **发送自动配置指令**：工具箱用 Android 分享发送一段以 `__FENZHI_AUTO_CONFIG__` 开头的文本（后面是 `/fenzhi-knowledge` 指令）。新版 DSH 识别标记后会自动新建 / 进入对话并发送，不需要用户再手点发送。指令要求 DSH 读取知识库、检查模块与 root、按流程执行一键配置 / 修复 / 必要重启，并汇报结果。

### 2.3 DSH 自动配置建议流程（知识库给 DSH 的执行指引）

1. 检查设备是否有 root（`id` / `su -c id`，或 DSH 手机操控的 root / Shizuku 通道）与已安装的 FENZHI 模块（`/data/adb/modules/fz_cqhide` 或 `modules_update`）及版本。
2. 检查模块脚本目录 `/data/adb/modules/fz_cqhide/scripts`（或 `/data/local/tmp/fz-cq`）是否可执行；必要时从模块 ZIP / 工具箱 / 已安装模块中定位。
3. 若模块尚未安装：提示用户先在 root 管理器刷入模块或通过工具箱安装，不要伪造安装；等待用户确认 / 解锁。
4. 已安装且有 root 时，按顺序执行：
   - 如环境模块尚未安装：`sh reinstall.sh`（会安装 Zygisk Next / TEE / HMA-OSS / PIF 等，可能清 `/data/adb` 其它模块，必须先获得用户确认）。
   - 重启并等待用户解锁（不替用户输入密码）。
   - `sh configure.sh` 执行一键配置；等待完成；按提示重启。
   - 如有 TEE / HMA / Maple / 春秋异常：按 `tee-diagnose.sh`、`fix.sh`、`hma-repair.sh`、`apply-hma.sh`、`switch-tee.sh` 等模块脚本与知识库建议处理；切换 TEE 模块后重启并再次配置。
   - 需要时执行 `disable-adb-dev.sh`，但先提醒会断 ADB；未经用户明确同意不要执行。
   - 完成后按 `status.sh` 体检并汇报；不要保证“全绿”。
5. 无 root / 权限不足 / 脚本缺失：明确说明缺少什么，让用户在 FENZHI Tool（轮椅页 / 一键配置环境）或模块 WebUI / root 管理器中手动操作；需要重启或锁屏解锁时停下等待。
6. 任何会清数据、改设备 ID、刷机、关闭 USB、重启的操作都需先向用户说明影响并得到确认。

## 3. 权限与自启动常见设置

- Android 13+：通知需 POST_NOTIFICATIONS；所有文件访问、安装未知应用、悬浮窗等需在系统设置单独允许。
- 小米 / HyperOS：设置 → 应用 → 授权管理 → 自启动；省电策略设为「无限制」；最近任务锁定工具箱 / DSH。工具箱尝试通过 AppOps 10008 与电池白名单自动开启，但厂商系统可能仍需手动确认。
- vivo / iQOO / OPPO / 华为 / 荣耀：在「后台运行 / 自启动 / 应用启动管理」中允许；工具箱会按能力尝试或引导到系统页面。
- 无障碍：设置 → 无障碍 → 已下载的服务里开启「FENZHI DSH」；root / Shizuku 下工具箱可自动写入，但系统可能重新校验 / 关闭。未开启无障碍会限制 DSH 手机操控与部分自动化。
- DSH root：Magisk / APatch 可通过工具箱 / 模块脚本尝试授权；KernelSU / SukiSU 需要在 Superuser 页手动给 `com.fenzhi.dsh` 授权；没有 root 时，DSH 不能执行模块配置脚本。

## 4. 安全与隐私

- 本知识库只用于本机设备与用户自己的账号 / 模块；不要用它绕过付费、破解或攻击他人设备。
- 模块与工具箱会自动重启、清文件、改系统属性、关闭 USB、授予权限；每项都有副作用，重要数据先备份，知道如何进入恢复 / 救砖。
- 不要在公开聊天中泄露卡密、验证码、账号密码、root 授权记录或设备敏感信息；知识库不包含服务端密钥。
- DSH 手机操控 / 无障碍可读屏并操作其他应用；DSH 的权限授予会扩大其可访问范围，请只在可信环境使用并检查已授权应用。
- 任何“自动配置”都不能跳过系统强制确认（解锁、安装确认、权限确认、root 授权）；这些步骤需要用户亲自完成。

## 5. 版本兼容提示

- 本知识库依据 FENZHI Tool 3.x 与 FENZHI 一键隐藏 v3.0/859 编写；如果工具箱或模块更新，按钮文案、权限列表、Lanzou 链接、DSH 分卷版本可能改变，以实际设备上的行为为准。
- FENZHI DSH 知识库通过托管技能 `fenzhi-knowledge` 安装；如果 DSH 版本过旧没有该技能，可先升级 DSH，或在对话中让工具箱更新 / 重新安装。
- 用户提供《环境的注意事项及各项解释.txt》的完整原文在 `environment-notes.md`；遇到封号 / 加密 / 观察期 / 人脸 / 暗区 / 账号风险等问题，先参考该原文，再结合检测器知识回答。
