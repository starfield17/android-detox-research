# 操作与验收指南

按具体型号、构建和用户逐项核对，候选组件及品牌差异见[组件表](components.md)，设备专项结果见[实机记录](devices.md)。

## 操作方式、恢复与验收口径

### 先区分三种结论

| 标记 | 用于什么 | 能据此做什么 |
|---|---|---|
| **实操支持** | 具体设备操作记录或公开机型反馈 | 采用相同路径前仍核对固件；写明只核验了包状态还是做过功能测试 |
| **试验候选** | 别的固件有处理依据，当前目标未验证；或只在组件数据库有说明 | 从单包可逆停用开始；不称为“已证明安全卸载” |
| **发现项** | 只发现包、权限、服务、SDK 或功能 | 先用设置/网络限制；没有处理依据时不给整包删除结论 |

`QUERY_ALL_PACKAGES` 是能力，服务运行是运行态，数据库有记录是本地采集，网络请求成功是传输结果。本文只在来源实际支持时使用“采集”“上传”等表述，不把这几者混写。UAD/UAD-ng/Canta 的分级可辅助筛选，不能替代固件回归；Canta 使用相同生态的组件资料，不是独立的第二次安全验证。[UAD 数据快照](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/blob/31e3dea4546c9b05eb975474d30ea7c88fd0b930/resources/assets/uad_lists.json)、[Canta 文档](https://github.com/samolego/Canta/blob/master/README.md)

### 多台手机、多用户与完整检查

本指南的通用 `adb` 命令适用于**只连接一台目标手机**的情况。两台同时连接时，先 `adb devices -l`，将命令改为 `adb -t 当前transport_id …` 或 `adb -s 自己的序列号 …`。**重启后 transport_id 可能变化**，不能把当前 ID 固化成以后脚本的设备身份。

```bash
adb shell getprop ro.product.model
adb shell getprop ro.product.device
adb shell getprop ro.build.display.id
adb shell getprop ro.build.version.release
adb shell am get-current-user
adb shell pm list users
```

前台用户不一定是 0；分身、工作资料和三星安全文件夹可能是另一用户。明确写 User 0 的操作，只影响那个用户，不自动覆盖其他空间。

已知包名至少同时查状态、路径、进程和服务。以下是一个包的检查模板；只将 `P` 改为表中确切包名：

```bash
P=com.mobiletools.systemhelper
adb shell pm list packages -u --user 0 "$P"
adb shell pm path "$P"
adb shell dumpsys package "$P"
adb shell ps -A
adb shell dumpsys activity services "$P"
```

输出保存本地后用电脑的 `rg -F` 查包名。进程名可能是自定义名或 `包名:子进程`，不能只用 `pidof 完整包名` 判断没有运行。两台设备的全量检查与包列表曾有差集，具体见[实机记录](devices.md)。 不将“包列表没有”直接判成“手机没有”。

必要时补查一次全量包状态：

```bash
adb shell dumpsys package packages > package-state-private.txt
```

不建议扫描器反复执行 `pm dump`。特定三星 One UI 9 报告显示它会连带执行 ActivityManager 全量 dump 并触发 Watchdog；`dumpsys package` 与 `pm dump` 不是同一条调用路径。[三星故障定位](https://github.com/Eynnzerr/TelemetryCleaner/issues/5)

### 停用、卸载、挂起的命令各自对应什么恢复

先保存该包完整 `dumpsys package`。重点记录**当前 Packages 段**的版本、路径和 `User 0`；更新系统应用的输出还可能有 `Hidden system packages` 原厂副本，不能把副本状态当成当前状态。

```bash
# 示例：一次只处理一个包；这一行请按目标表选择
P=com.oplus.statistics.rom

# 停用，保留数据和系统 APK
adb shell pm disable-user --user 0 "$P"

# 恢复“停用”：显式启用
adb shell pm enable --user 0 "$P"

# 如果操作前 enabled=0，要精确恢复原“默认状态”，用这一条
adb shell pm default-state --user 0 "$P"
```

`enabled=0` 为默认，`1` 为显式启用，`2` 为 disabled，`3` 为 disabled-user；`stopped` 是另一属性，**`stopped=false` 不等于进程正在运行**。持久进程还可能在停用后暂留内存，[Moto Xlog](devices.md) 是一个实例。

用户级卸载与恢复：

```bash
P=com.coloros.regservice

# 只对指定用户卸载；通常会删除该用户的数据
adb shell pm uninstall --user 0 "$P"

# 确实需要保留原数据时，才使用 -k，而不是与上面一条连续执行
# adb shell pm uninstall -k --user 0 "$P"

# 恢复已卸载的系统包：前提是原包仍被系统识别/保留
adb shell cmd package install-existing --user 0 "$P"
adb shell pm enable --user 0 "$P"
```

**只写 `pm enable` 不能恢复 `installed=false` 的包。** 若固件支持，也可用 `pm install-existing --user 0`。`install-existing` 不会找回已被卸载清除的私有数据；已被 Root 模块遮蔽的原包应先解除遮蔽，真正删除的 APK 则需恢复同版镜像/原文件。不要拿其他版本、其他签名的同名 APK 作为系统包恢复物。[ADB 官方命令说明](https://developer.android.com/tools/adb#pm)

挂起不是停用的等价替代：

```bash
P=com.opos.ads
adb shell pm suspend --user 0 "$P"
adb shell pm unsuspend --user 0 "$P"
```

它主要限制应用交互等行为，不保证所有后台服务停止。若本机返回 `new state: default`、`suspended state: false`、`DELETE_FAILED_USER_RESTRICTED` 或 SecurityException，应按实际状态判失败；不连续堆叠不明绕过命令。

[组件表](components.md)恢复栏简写：**E = `pm enable`（或按原值 `default-state`）；R = `install-existing` 后再启用；S = `pm unsuspend`；UI = 重新打开对应设置。** 均明确指定原用户。

## 核心耦合时怎么继续处理

### 安装干预按环节做，不把安装器与扫描器合并

| 环节 | 处理方式 | 验收与退路 |
|---|---|---|
| 每个安装来源的许可、纯净/增强模式、三星 Auto Blocker | UI 关闭不要的额外限制；对文件管理器/浏览器分别授予需要的安装来源权限 | 用实际来源点 APK，保留系统签名与包完整性校验 |
| 独立扫描引擎 | 已验证的 Moto Engine 可保持停用；其他型号先单包试停 | 安装器应能结束，分别测首次安装和覆盖更新；E |
| 安装辅助/收尾页 | AppDetail 等先看固件依赖，不能因旧版成功就照搬 | 卡“正在安装”、卸载不收尾，马上 enable；曾 suspend 则先 unsuspend |
| 安全中心 Provider/策略查询 | 先确认完整组件名和调用失败是否能容错；可以组件级试验，但目前两机未做 | 安装器可能等待结果或崩溃；组件 E；不提供猜测的 Provider 禁用清单 |
| Android 包管理、权限控制器 | 保留系统安装与授权基本链 | 换一个安装器 App 不会自动绕过系统包管理或厂商验证器 |

`verifier_verify_adb_installs=0` 只针对 ADB 安装验证相关设置；`package_verifier_enable=0` 也不能保证厂商全部扫描关闭。两台设备的原有状态见[实机记录](devices.md)。不把 `adb install` 成功当作文件管理器 UI 侧载成功，也不以关闭校验设置代替独立引擎验证。

### 子组件级停用：小范围可逆，但并非什么方法都能禁掉

先在目标包 dump 中找到完整 Service/Receiver/Provider 名称。下面的示例针对 **GuardProvider 的 AiGuardService**（SecurityCenter 的本地画像库 `fraud_detection_data.db` 位于另一进程，需单独处理）：

```bash
# 以下为小米 Gist 中出现的服务，仅在本机确实存在时试验；目标固件未验证
adb shell pm disable-user --user 0 com.miui.guardprovider/com.miui.guardprovider.aiguard.AiGuardService

# 对同一个组件恢复
adb shell pm default-state --user 0 com.miui.guardprovider/com.miui.guardprovider.aiguard.AiGuardService
```

需核对操作前组件是否已有 enabled/disabled 覆盖，按原值恢复。普通 Java 方法、内部 SDK 或已经合并到进程里的逻辑不能靠猜一个 `包名/类名` 来禁；组件停用也不保证同包其他路径不再进行本地记录。小米行为库的进一步关闭需要匹配版本的 Hook 或修改方案，现有资料不足以给出一个已验证的统一方法。[服务出处](https://gist.github.com/std-microblock/c38cacab22bf0fffb94b247e09a4d948)

### 网络隔离与 AppOps 的实际边界

1. **厂商自带联网控制**：若能分别关闭 WLAN、移动数据、后台网络，按目标包处理并复查。部分系统特权包存在底层豁免，UI 关闭后仍需核对实际流量。
2. **无 Root VPN 防火墙**：可作为不能停用时的退路，但 Android 每个用户同一时间通常只有一个活动 VPN。正在使用 Hiddify VPN 时，不能再假定另一 VPN 防火墙能同时工作；应在同一网络方案内整合规则，或使用路由器/Root 路线。[Android 官方 VPN 约束](https://developer.android.com/develop/connectivity/vpn)
3. **DNS/路由器阻断**：只加入来源已确认的目标域名，观察失败是否会卡住必要功能。硬编码 IP、HTTPDNS、其他网络和共享域名可能绕过或造成连带影响；不直接导入来历不明的“反诈域名大全”。
4. **Root / ADB eBPF 按 UID 防火墙**：先根据 `dumpsys package` 区分目标包属于哪一类网络拓扑（两台实机的完整拆解见[实机记录](devices.md)）：
   - **独立 UID + 有 `INTERNET` 权限（首选封网目标）**：如 Neo7 的 `com.oplus.appdetail`（`10105`）、`com.coloros.phonemanager`（`10128`）、`com.ted.number`（`10115`）、`com.oplus.metis`（`10114`）、`com.oplus.dmp`（`10135`）、`com.oplus.deepthinker`（`10208`）、`com.oplus.gleanerservice`（`10236`），以及 Moto 的 `com.motorola.ccc.devicemanagement`（`10245`）、`com.motorola.deviceguard`（`10279`）、`com.zui.sdac`（`10142`）、`com.zui.deviceidservice`（`10115`）、`com.motorola.aiservices`（`10169`）、`com.motorola.bach.modemstats`（`10255`）。按 UID 阻断可在保留本地 Activity / ContentProvider / 系统服务绑定的同时切断外连。
   - **无 `INTERNET` 权限的本地采集/IPC 组件**：如 Neo7 的 `com.coloros.securityguard`（`10189`）、`com.oplus.apprecover`（`10110`）、`com.oplus.audiomonitor`（`10176`），以及 Moto 的 `com.motorola.motocare`（`10259`）、`com.motorola.dciservice`（`10292`）、`com.motorola.help.extlog`（`10188`）、`com.motorola.android.nativedropboxagent`（`1007`）。此类组件通过 ContentProvider/Binder 将数据交给其它联网包（例如 `motocare` 交由 `ccc.devicemanagement` 的 `CheckinService`），需通过包状态或拦截下游发送方处理。
   - **多包共享的系统核心 UID**：如 Neo7 上 49 个包共用的 `android.uid.system`（`1000`，含 `olc`、`obrain`、`onetrace`、`lfeh`、`qualityprotect`、`powermonitor`、`safecenter`、`sau`、`mcs`）以及 `android.uid.phone`（`1001`）。切勿按 UID 整组断网，应改用单包 `pm disable-user` 或子组件/定时任务控制。防火墙规则必须同时覆盖 IPv4 与 IPv6。
5. **AppOps 后台/用量限制**：是补充，不能等同卸载，也不保证特权组件所有采集入口都受其控制。记录原模式；恢复原 allow/default/ignore 等值，不用全局 reset 清空其他偏好。

证书固定会影响中间人解密，**不阻止防火墙丢包**。相反，阻断上传也不保证不再本地采集；若数据先缓存在本地，解除网络阻断后可能补发。短信型 AutoReg 不在 IP 防火墙覆盖范围内。

### 换开源系统（LineageOS / 类原生）、刷国际版与 Root 路线

1. **终极方案：解锁 Bootloader 刷入 LineageOS 等开源系统（或官方 Global / `RETAIL` 固件）**：
   - 在原厂国行 ROM 上逐包“脱毒”本质上是受限于固件封闭性的止损手段；只要设备支持解锁 Bootloader 且有成熟设备树（Device Tree），直接刷入 **LineageOS**、CalyxOS、crDroid 等开源 AOSP 系统，即可一次性连根拔除所有厂商特权反诈、云控与运营商 DM 框架。
   - **存量主力机的数据迁移铁律（新机先刷系统、再迁数据）**：由于解锁 Bootloader 与跨 ROM 刷机必然触发硬件级格式化 `/data`（销毁 FBE 密钥），对于已经承载大量高价值状态的存量主力机（如本机唯一 Passkey、Telegram 唯一登录会话、去中心化钱包助记词/私钥、各类 2FA 令牌与端到端加密聊天库），**不建议在无备机状态下直接原地洗机**。工程上最稳妥的路径是：**当前主力机先原地深度减毒止损；待购入下一台明确支持解锁的设备时，在新机空机状态下第一时间刷好目标海外/开源系统，再将旧机的重要会话、Passkey 与密钥点对点平滑迁移过去**。本仓库的两台 Moto 设备已在 2026-12-01 与 2026-12-02 完整跑通这一闭环（见[实机记录](devices.md)）。
   - **机型可行性分化**：一加、部分高通版小米/Redmi 与摩托罗拉历来是解锁与海外包生态相对友好的阵营；而华为/荣耀、vivo/iQOO 已关闭解锁，小米 HyperOS 大幅提高解锁门槛，联发科天玑机型（如 realme Neo7）与部分冷门中端新平台（如高通骁龙 7s Gen 2 的 `portov`）则缺乏稳定的第三方开源 ROM 树。对有同款海外硬件的机型（如部分 Moto / 一加），在核对硬件代号、分区表、基带与防回滚（Anti-Rollback）后刷入官方 Global/`RETAIL` 国际版固件，是摆脱国行特供组件的务实捷径。
2. **国行 Moto 跨刷海外官方 `RETAIL` 固件排坑与硬红线（基于 `roadstr` / `portov` 实测）**：
   - **严防同名机型与硬件代号混淆**：厂商可能跨年复用机型营销名。例如 2025 款国行 `moto g100` 实际硬件代号为 `portov`（`XT2533-4`，骁龙 7s Gen 2，海外对应 `G67 Power 5G` / `G36 5G`），与 2021 款骁龙 870 的 `nio` **完全不是同一硬件**，切勿混刷固件或 Recovery；`moto X70 Air`（`XT2601-1` / `roadstr`，骁龙 7 Gen 4，海外对应 `Edge 70`）亦不可与 `X70 Air Pro` 混淆。刷机前必须用 `fastboot getvar all` 核对 `product`、`sku` 与基带版本并本地存档。
   - **五条防砖硬红线**：
     1. **跨区后严禁回锁 Bootloader**：国行硬件跨刷海外官方 `RETAIL` 包后必须永久保持 BL 解锁，切勿执行 `fastboot oem lock`（区域/CID 校验不匹配极易变砖）；脚本生成后须人工复核确认 **0 条回锁指令**。
     2. **未迁完数据前绝不解锁 BL**：Motorola 执行 `fastboot oem unlock <KEY>` 会强制硬件格式化 `/data` 且不可逆；官网申请的 20 位解锁码绑定设备硬件串、不会过期，可提前领好但留到清机/迁移后再执行。
     3. **严守防回滚（ARB）底线**：新机拆箱后在决定跨刷前不要随意触发国行 OTA 抬高版本；若目标设备已在较高 Android 大版本（例如 `portov` 已在 Android 16，而镜像站国行底包仅存 Android 15），**严禁降刷旧大版本**，应同代平刷或升代跨刷。
     4. **跨区必用 `flashfile.xml`，勿用 `servicefile.xml`**：跨区刷机必须走含 `erase userdata` 的完整清单；Linux 下建议将 `flashfile.xml` 解析为 `set -e` 的逐行 `fastboot` 脚本，先完成压缩包 `unzip -t` 与清单内全部镜像的 MD5/SHA-1 校验再写入，并在脚本开头强制检查：仅连接单台目标设备、固定 `-s <SERIAL>`、`product` 兼容 `codename` 与 `codename_*` 前缀（防国行设备返回 `*_cn` 导致误拦）。
     5. **多机插线物理隔离**：刷机时直接物理拔掉其余 Android 设备，避免 `fastboot` 误刷。
   - **四个现场实操细节**：
     1. **低温与电量保护**：冬季运输或刚拆封设备电池内阻高、带载压降明显（`getvar battery-voltage` 偏低），在写入二十余块 `super.img_sparsechunk.*` 前建议先回温并快充至 55%–60% 以上。
     2. **OEM 解锁等待与屏幕物理确认**：部分新机开机后开发者选项中的“OEM 解锁”呈灰显时，需保持联网待其亮起（勿反复恢复出厂清零计时）；执行 `fastboot oem unlock <KEY>` 后，新机型通常会在手机屏幕弹出物理确认菜单（约 30 秒超时，超时返回 `FAILED (remote: '')`），需及时按音量键选择并用电源键确认。
     3. **旧机洗机前解除 FRP 锁**：先移除设备内所有 Google / 联想账号、关闭“查找我的设备”、取消锁屏密码（或走系统设置内的正式恢复出厂设置），进 Fastboot 复核 `frp-state: no protection (0)` 再刷机，防止跨区开机后卡在无梯子环境打不开的 Google 激活验证页。
     4. **国内网络环境的首次开机向导**：刷完海外包首次开机时，先选离线跳过 Wi-Fi 与 Google 登录直接进入桌面，打开 USB 调试并用 ADB 侧载代理客户端导通网络后，再登录 Google 账号与 Play 商店（避免直连卡死在“正在检查更新”）。
   - **场景分岔警告（不适合国内主流支付日用机）**：跨区海外包 + 长期解锁 BL 会带来开机约 5 秒解锁警告屏、部分国内银行/医保/支付 App 生物识别与风控受限（且 Google Wallet 线下 NFC 闪付不可用），以及无代理环境下 GMS 后台持续重连耗电。**该路线适合海外核心机或专走代理的专用机；若设备面向国内日常高频支付/家人国内日用，更建议保留未解锁国行固件并做原厂减毒。**
3. **「新机先刷系统、后迁数据」通用分级迁移 Checklist（脱敏参考）**：
   - **Tier 0（硬件/本机绑定凭据，不可依赖云恢复）**：逐项确认自托管加密钱包助记词、各类 2FA（特别注意 **企业/工作/学校账号的认证器与 Passkey 往往不会自动云恢复**，须在新机逐一新增绑定并实测出码/推送）、游戏/平台令牌恢复码（防误删触发数日交易冷却）。
   - **Tier 1（无云端或需旧机在线接力的端到端加密通讯）**：纯本地加密或去中心化通讯（如 Signal 须走同 Wi-Fi 设备直传或加密本地备份短语；Session / Keet 须提前核对助记词/恢复密码）；依赖旧机收 App 内验证码的服务（如 Telegram）须在旧机仍联网在线时完成新机登录接力。
   - **Tier 2（侧载 APK、本地词库与外部数据目录）**：从旧机批量只读提取非 Play 商店 APK 时，注意过滤掉旧机原厂厂商系统包（如国行 `com.motorola.*`），避免装入海外系统冲突；**在 Android 17 等新版本上，需要还原 `/sdcard/Android/data/<pkg>` 的 Play 商店应用，建议先从 Play 商店装好对应 App 再推送外部数据目录**，避免提前建目录引发 UID/权限归属不匹配。
   - **双机并行留观期**：切勿迁移当天立刻双清旧机。先将旧机切飞行模式静置留观 **3–7 天**，确认新机上所有高敏登录、2FA 推送与核心业务均至少真实触发过一次后，再对旧机执行退账号、解 FRP 与洗机处置。
4. **原厂 ROM + Root / Systemless 遮蔽**：
   - 若已解锁 BL 但因相机算法、VoLTE 或本地功能暂留原厂系统，Root 可让受保护的 `pm` 操作（如 vivo 的 `com.vivo.devicereg`）以 UID 0 执行，或配合 AFWall+（iptables/nftables）与 LSPosed 模块（如 RegBlocker）做精准拦截。
   - 优先使用用户级状态处理或按实机路径设计的 systemless 遮蔽模块；不直接 remount 分区批量 `rm` 系统 APK，以免破坏 AVB 校验与 OTA 增量条件。

## 云控、预装恢复与更新后的复查

### 区分更新功能，不为了阻止一个包回归就删除全部更新体系

| 链路 | Neo7 当前组件 / 其他品牌线索 | 可做的较小处理 | 代价与事实边界 |
|---|---|---|---|
| RUS/运行配置 | Neo7 `com.oplus.romupdate` 17.0.8 | 先关相关功能的云配置/体验项；缺 UI 时考虑确认后的通信限制 | 可能影响兼容性与网络策略下发 |
| 系统应用更新 | Neo7 `com.oplus.sau` 17.0.23、`com.oplus.sauhelper` 1.17.0；荣耀 `com.hihonor.systemappsupdater` | 系统应用更新页、商店自动更新逐项关闭，保留手动入口 | 组件修复时效降低；拒绝 disable 就记录真实失败，不连续删除依赖 |
| 定制资源/配置 | Neo7 `com.oplus.cota` 2.2.4，CotaService 实际运行 | 无明确恢复行为前先保留、观察 | 运营商/区域定制与配置更新能力减少 |
| 已卸载预装恢复 | Neo7 `com.oplus.apprecover` 17.0.10，`/product/priv-app/MDSService` | 不使用恢复预装功能时可列后续试停：`adb shell pm disable-user --user 0 com.oplus.apprecover`；E | 设置中的“恢复预装应用”入口失效（该包无 INTERNET 权限） |
| 推送/云底座 | Neo7 `com.heytap.mcs` 5.38.4、`com.heytap.htms` 2.3.2 更新层 | 先切具体订阅、体验或联网；整包后置 | 可能影响厂商消息、账号与云服务功能 |
| OS OTA | Neo7 `com.oplus.ota`、Moto `com.motorola.ccc.ota`、荣耀 `com.hihonor.ouc` | UI 关闭自动下载/夜间安装，升级前后人工复查 | 关闭自动下载与夜间安装，保留手动升级入口 |

Reno9 / ColorOS 15 的记录还显示 `sauhelper` 可以停，而部分包会拒绝 disable；版本差异应保留。[公开操作记录](https://github.com/byteharbor-k2/Secure-3C-Device/blob/main/docs/03-app-management/Chapter_1/1_debloat-main-system.md) “包有自更新能力”“云端可下发配置”“已发生用户卸载状态恢复”是三个事实，不能互相替代。

### 发生哪些事件后要复查

普通重启、插拔/换 SIM、联网恢复、系统应用更新、OTA、分身/工作资料创建、云备份恢复、恢复预装、恢复出厂设置后，都检查既有处理清单。不同事件触发不同变化，不推断每次都会恢复。

记录：型号、构建、用户、包名、当前/系统副本版本、codePath、installed/enabled/suspended、服务/进程、功能测试。没有 `Success` 或状态没变，不能记成已完成；包路径存在不自动等于当前用户安装。

```bash
# 每次只查一个此前已处理的包
P=com.coloros.regservice
adb shell dumpsys package "$P" > package-after-private.txt
adb shell pm path "$P"
adb shell ps -A > processes-after-private.txt
adb shell dumpsys activity services "$P"
adb shell logcat -b crash -d -t 200 > crash-after-private.txt
```

同时查 `pm list users`，对每个**实际存在并有授权处理范围的用户**读取 package 状态。User 999、10、95、150 等只是样本，不能照着数字删除不存在/未授权的空间。

若被恢复，先看是包变名、原更新层被回退、用户安装位重新打开，还是仅设置开关重置。核对新版本后，**只重放该包原先验证过的动作**；保留旧/新差异，不执行全品牌的一键清理列表。不能对目标作用域以外用户直接批量操作。

### 自动清理应有的边界

优先人工复查；若以后确实需要自动执行，只允许自己的“已验证清单”，校验机型/固件变化，保存原状态，失败停止并报告，不扫描到一个可疑名字就新增删除目标。Shizuku 重启后可能需重启服务，Root 模块/脚本也可能因 OTA 失效；自动器自己不是永久在线的保证。[项目自动清理说明](https://github.com/Eynnzerr/TelemetryCleaner/blob/0b2cbc303cec7d3af79d528f947025300d6819a5/README.md)


## 验收清单

### 每处理一个包，至少留下这些结果

| 处理目标 | 当场检查 | 后续实际功能检查 | 出现问题怎样回退 |
|---|---|---|---|
| DM/自注册 | 各用户 installed/enabled、进程/服务、包路径 | 拨出/接听、短信收发、主副卡数据、VoLTE/VoWiFi、飞行模式恢复、换卡；只测实际使用的业务 | 先 E；卸载过先 R。恢复后重启并重测 |
| 扫描引擎/安装辅助 | 停用状态、扫描日志、安装器是否返回完成 | 文件管理器/浏览器的 UI 侧载、覆盖安装、卸载收尾、常用商店更新；ADB 单独测 | E；如果是挂起则 S；不要首先清安装器或权限数据 |
| 统计/日志 | 状态、persistent 主/子进程、服务、客户端重试频率 | 设置搜索、电池/耗电页、常用智能功能；重启后观察一段时间 | 按原 enabled 状态恢复；诊断功能必要时临时启用 |
| 网络阻断 | 对应网络上的实际请求/流量是否被拒绝 | 移动数据和 WLAN 分别测；必要功能不应卡死 | 删除新增的具体规则，别 reset 全机防火墙偏好 |
| 云控/更新 | 先证明自动下载/配置或恢复行为是什么 | 系统应用更新和 OTA 分别测试，不用一个结果包办 | UI 开关恢复；按包 E/R，别从第三方随便补系统 APK |

电话、短信等测试会影响通信或费用，后续执行 agent 应在用户明确指定测试方式/号码后实施；不自动拨号、发消息或拨紧急号码做测试。两台设备均未做这类外发测试。

各机型的未完成验证与已观察结果见 [实机记录](devices.md)。

<a id="next-stage-todo"></a>

## 下一阶段候选 TODO

2026-12-08 修订。截至 2026-12-02，海外核心线与旧机处置已通过**双 Moto 跨刷海外官方 `RETAIL` 固件**完整闭环（**moto X70 Air** 接棒为海外核心无卡主力机，**moto g100 (2025)** 完成迁出后亦切至海外 `RETAIL` 专用机）；当前原厂国行减毒维护重点收口至 **realme Neo7（国内日常软件专用机）**。具体进展与后续计划如下：

### P0：双 Moto 跨区刷入海外官方 `RETAIL` 闭环（✅ 2026-12-02 已收官）

- [x] **历史止损阶段（2026-11-20，moto g100 国行 MYUI 8）**：在未洗机前提下完成 26 项国行/ZUI/联想常驻遥测包 `pm disable-user --user 0` 与 7 项耦合 Checkin/安全包 AppOps 剥权（明细保留在[实机记录](devices.md)，供仍停留在国行 MYUI 8 的同机型参考）。
- [x] **新机先刷后迁闭环（2026-12-01，moto X70 Air `XT2601-1` / `roadstr`）**：空机状态下官方解锁 BL（不回锁），54/54 步刷入海外官方 Android 17 `ROADSTR_RETAIL_17_A171WRH.35-10`；实测海外 12 个常见推广/DMA 存根出厂均为 `DISABLED`；完成旧机核心凭据、侧载包与本地数据平滑迁入。
- [x] **旧机留观后转型收官（2026-12-02，moto g100 (2025) `XT2533-4` / `portov`）**：确认所有高敏凭据在新机可用并清空账号/FRP 后，官方解锁 BL（不回锁），49/49 步刷入海外官方 Android 16 `PORTOV_RETAIL_16_W1VTS36H.22-20-3-2-4`（基带同源、38/38 镜像校验通过）。

### P0：realme Neo7（国内软件专用机）深度卸载/停用与反诈开关清零

- [x] **关闭实机检出的反诈与风控隐藏 Settings 开关（2026-11-20 已完成）**：`fraud_app_observer_switch`（`1→0`）、`oplus_ai_fraud_guide_trigger_mask`（`11→0`）、`oplus_customize_harass_intercept_mark_number_fraud`（`3→0`）均已回读确认为 `0`。
- [x] **停用中央 DRS 遥测守护进程、日志链、AI 画像与功能冗余包（2026-11-20 已完成 33 项 `enabled=3` + 20 项 AppOps 剥权）**：
  - 已停用 `com.oplus.framework.network.drs` 等 33 个包（完整列表见[实机记录](devices.md)）。
  - 针对 ColorOS 17 同时拦截 `disable-user`（回读保持 `default`）与免 Root `uninstall --user 0`（返回 `Failure [only root can delete system app for a particular user]`）的 9 个受保护包（`opos.ads`、`olc`、`assistantscreen`、`quicksearchbox`、`pictorial`、`instant.platform`、`browser`、`gleanerservice`、`pantanal.ums`），已连同 11 个核心耦合包一并完成 `RUN_IN_BACKGROUND` / `RUN_ANY_IN_BACKGROUND` / `GET_USAGE_STATS` 剥权（`ignore`）与 `force-stop`，其中 `opos.ads`、`quicksearchbox`、`pictorial`、`instant.platform`、`browser`、`gleanerservice` 进程已彻底清零。

### P1：Neo7（及仍留守国行 MYUI 8 机型）的「AppOps 持久化剥权 + Sing-box 按独立 UID/域名阻断」

由于现代国行组件外连几乎全部走标准 HTTPS/QUIC（443 端口），且免 Root 下的 App Manager eBPF 防火墙存在**重启即清空、开机 `BOOT_COMPLETED` 阶段完全裸奔**的缺陷，同时另装 VPN 防火墙（Rethink/NetGuard）会与现有的 **Hiddify** 争夺唯一的 `VpnService` 槽位，联网隔离直接采用**「原生控制 + 复用 Hiddify (Sing-box)」**组合：

- [x] **对不可整包停用的复合包实施 `cmd appops` 后台与统计剥夺（2026-11-20 已完成基础项）**：Neo7 共 20 个包、Moto 国行旧状态共 7 个包已完成 `RUN_IN_BACKGROUND` / `RUN_ANY_IN_BACKGROUND` / `GET_USAGE_STATS` 置 `ignore`；后续按需补充 `WAKE_LOCK`、`ACCESS_FINE_LOCATION` 等细粒度项。
- [ ] **在代理核心（如 Sing-box）按 `package_name`（独立 UID）与域名执行 `reject` 阻断。** 利用本文已建立的独立 UID 矩阵，将高危独立 UID 包及其遥测域名直接指向 `block/reject`（确保它们未被排除在 VPN 分流列表外）：
  - **Neo7（当前待配）**：`com.oplus.appdetail`（`UID 10105`，保留本地安装收尾 UI 的同时切断安装云检）、`com.coloros.phonemanager`（`UID 10128`，切断安天/病毒云查杀与 NearX 埋点外连）、`com.ted.number`（`UID 10115`，切断 `nationalantifraud.parse.ParseJobService` 外连）、`com.oplus.cota`（`UID 10097`）、`com.oplus.romupdate`（`UID 10186`）、`com.heytap.htms`（`UID 10171`）、`com.heytap.openid`（`UID 10116`）。
  - **Moto 国行 MYUI 8（供仍留守国行固件的同机型参考）**：`com.motorola.deviceguard`（`UID 10279`）、`com.motorola.ccc.devicemanagement`（`UID 10245`）、`com.motorola.bach.modemstats`（`UID 10255`）。
- [ ] **叠加系统自带联网控制与 Private DNS（加密 DNS 过滤）。** 对未被系统白名单豁免的独立 UID 包，同时在系统应用详情中关闭 WLAN 与移动数据权限，并配置支持自定义规则的加密 DNS（如 NextDNS / AdGuard DNS），填补开机阶段代理启动前的联网空窗。

### P1：高隐私权重用户入口的「开源替换 + 原厂包停用」与侧载绕过

仅针对本身握有高敏感输入数据或承担前端拦截的原厂应用做替换（替换后必须同步 `pm disable-user` 或断网原厂包；不折腾收益极低且易破坏双卡 VoLTE 的系统拨号器替换）：

- [x] **离线开源输入法落地**：海外主力机已采用开源离线输入法 **Trime（同文）**；Neo7 等国行设备同样建议设为默认并停用/断网原厂定制输入法。[Fcitx5 for Android](https://github.com/fcitx5-android/fcitx5-android)、[Trime](https://github.com/osfans/trime)
- [ ] **Neo7 浏览器与全局搜索替换**：以 Firefox / Cromite 设为默认浏览器，并继续通过系统联网控制与 AppOps 限制受保护的 `com.heytap.browser`、`com.heytap.quicksearchbox`。
- [ ] **Neo7 侧载安装通道绕过（`InstallerX Revived` + Shizuku）**：利用 Shizuku 授权 InstallerX 直接向系统提交底层 `PackageInstaller.Session`，绕开 ColorOS 点击 APK 时调起 `OppoPackageInstaller` → `KeKeAppDetail` 的风险拦截页与账号验证弹窗。[InstallerX Revived 说明](https://github.com/wxxsfxyzm/InstallerX-Revived/blob/main/docs/README_CN.md)

### P2：按需抓包补全域名表与国内商业 App 沙箱隔离

- [ ] **按需抓包提取残余未知域名。** 仅在需要将特定组件的残余外连域名补充进 Sing-box / NextDNS 黑名单时，临时启用 PCAPdroid 采样目标 UID 的 DNS 与 SNI/IP，采样完毕即恢复常驻代理。[PCAPdroid 说明](https://emanuele-f.github.io/PCAPdroid/quick_start.html)
- [ ] **国内商业 App 的工作资料夹（Shelter）隔离与同步脱毒。** 若使用 Shelter 建立工作资料夹（User 10）关押国内商业 App（防止跨应用读取文件与完整包列表），必须在建好资料夹后立即对该用户空间执行一套 `--user 10` 的系统遥测组件清理脚本，防止厂商组件在新用户空间复活。[Shelter 说明](https://github.com/PeterCxy/Shelter/blob/master/README.md)
