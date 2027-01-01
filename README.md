# Is Minecraft

> 该仓库与 PCL Clock 联动使用更佳。

**Is Minecraft** 是一款面向 Android 设备的 **Minecraft: Java Edition** 启动器。

它以 **Zalith Launcher 2 / PojavLauncher** 的移动端 Java 启动方案为底座，界面按 **PCL2（Plain Craft Launcher 2）** 的版式与交互重新打造，叠加半透明液态玻璃外观；在此之上重做了下载、登录、三端互联与游戏内触控，并移植了 Windows 端 PCL Clock 的加载动画与视觉元素。

在 Windows 电脑上安装 **PCL Clock**，与本启动器一起使用（三端互联、局域网直传文件等）体验更佳。

---

## 目录

- [简介](#简介)
- [功能详解](#功能详解)
  - [启动与实例管理](#启动与实例管理)
  - [下载与安装](#下载与安装)
  - [登录与账户](#登录与账户)
  - [三端互联](#三端互联)
  - [游戏内触控与操作方案](#游戏内触控与操作方案)
  - [界面、主题与个性化](#界面主题与个性化)
  - [加载动画与产品动画](#加载动画与产品动画)
  - [插件系统](#插件系统)
  - [百宝箱与实用工具](#百宝箱与实用工具)
  - [下载管理与通知栏](#下载管理与通知栏)
- [底层与技术栈](#底层与技术栈)
- [项目架构](#项目架构)
- [插件开发协议](#插件开发协议)
- [性能与体验细节](#性能与体验细节)
- [兼容性与已知限制](#兼容性与已知限制)
- [基本信息](#基本信息)
- [声明](#声明)
- [致谢](#致谢)

---

## 简介

| 一句话 | 说明 |
|---|---|
| 是什么 | Android 上的 Minecraft Java 版启动器 |
| 长什么样 | PCL2 风格界面（顶栏胶囊页签 + 左栏列表 + 右侧卡片内容区）＋液态玻璃质感 |
| 怎么跑起来 | 内置 JVM / LWJGL / 图形桥接，在手机上运行 Java 版游戏 |
| 差异化 | PCL2 界面的完整移植、三端互联局域网直传、仿基岩版触控方案、Windows 版加载动画移植 |
| 和谁搭配 | Windows 端 **PCL Clock**（联动使用更佳） |

---

## 功能详解

### 启动与实例管理

- **多实例**：可新建、复制、删除、重置游戏实例；每个实例独立保存版本设置（渲染器、内存、Java 参数、窗口分辨率等）。
- **版本安装**：支持原版游戏，以及 Fabric、Forge、NeoForge、Quilt、OptiFine 等加载器的安装；保留 Cleanroom 加载器支持。
- **实例设置**：按 PCL2 的分栏逐项还原——版本设置、渲染器选择、内存分配、Java 参数、控制布局、Mod 管理等。
- **启动流程**：
  - 启动前的准备、加载、校验各有对应界面与提示，不会「点了没反应」；
  - 启动失败会给出可读的错误提示与崩溃页（带插画与日志入口）；
  - 启动日志可查看、可复制，便于排查。
- **性能优化**：
  - 启动时若用户未自行指定 `-XX:` 参数，自动追加一套 G1GC 低停顿参数（如 `MaxGCPauseMillis=50`、提前并发标记、拆分混合回收等），减少游戏内 GC 卡顿；可在「设置 → 启动 → 高级选项 → GC 选项」里选择「标准 G1GC / 调优 G1GC」（默认调优）；
  - 进入游戏时把窗口刷新率提升到屏幕支持的最高档（同物理分辨率下取最高刷新率），不再被系统默认 60Hz 限制；

### 下载与安装

- **高速下载引擎**：自研分段多线程下载，默认 **32 条并发连接**，可在「设置 → 下载 → 最大线程数」调整（下次下载生效）。
- **智能分段**：探测服务器是否支持范围请求，按连接实测速度择优，动态拆分分段；对按连接限速的镜像尤其有效。
- **稳定性**：断点续传、自动重试、失败自动换源（自动 / 官方 / 镜像）。
- **下载内容**：
  - 游戏本体与各种加载器；
  - 社区资源：Mod、整合包、资源包、光影包、存档；
  - 资源来源支持 **Modrinth**、**CurseForge** 及镜像源（未配置 CurseForge API Key 时自动走镜像）。
- **整合包**：本地导入、系统分享接入、安装前自定义版本名、失败自动清理不完整版本；支持导出整合包（按 PCL 匹配规则打包）。
- **资源详情页**：支持多级页面栈（资源详情 → 前置资源 → 返回逐层退回）。

### 登录与账户

- **离线账户**：无需联网即可使用。
- **微软正版验证**：OAuth 设备码授权流程，可在应用内填写 Client ID；授权页用内置浏览器打开，失败时可一键交回系统浏览器；授权完成后自动收尾返回启动器。
- **第三方认证（外置登录）**：支持 authlib-injector 规范；新建账户时先选服务器（用过的 + 内置 LittleSkin 预设，也可手动输入）；自动补全 `/api/yggdrasil`，读取站点 `meta.serverName` / `meta.links.register` 显示站点名与注册链接；用过的服务器会记住。
- **多账户与角色切换**：可保存多个账户，切换皮肤与角色；认证返回 403 时尝试一次当前角色的会话恢复。
- 凭据本地保存（登录态与设置由 MMKV 持久化）。

### 三端互联

不经过网页端、不依赖外网，在同一个 Wi-Fi 下直接收发文件：

- **自动发现**：手机端与电脑端（PCL Clock）在同一局域网会自动发现对方；没有蓝牙权限要求（纯 Wi-Fi / 局域网）。
- **手动添加**：路由器开启 AP 隔离等导致搜不到时，可手动填写对方 IP 添加设备。
- **发送文件**：
  - 支持一次多选 / 追加多个文件，显示文件列表与大小；
  - 可点单个设备发送，也可「发给全部在线设备」；
  - 文件直接流式传输，任意大小不占内存；进度带实时速率；
- **接收文件**：
  - 对端发来请求时弹窗询问「接收 / 拒绝 / 都收下」；「都收下」为 10 分钟内自动接收该设备后续文件（批量传文件不用逐个点）；
  - 接收前校验本机剩余存储空间，空间不足直接拒收并记录原因；
  - 同意后保存到「下载/PCLClock」（失败回退到应用私有下载目录），并可在传输记录里一键打开；
  - 文件名做清洗（去路径分隔符、控制字符，长度截断），头部长度有上限，避免异常数据攻击；
- **传输记录**：记录每笔传输的发送方、大小、保存位置，成功/失败状态清晰。
- **公网中转（FRP）**：模块与页面已按完整形态预留（中转服务器地址、端口、令牌、房间码、连接/刷新/发送/接收），但目前在编译期锁死（`PclFrpRelayGate.ENABLED = false`），界面入口已隐藏，待独立的身份验证系统（账号校验 + 房间票据 + 加密 + 审计）上线后再开放。

### 游戏内触控与操作方案

- **保留原有方案**：启动器原本的经典触控按键、手势与虚拟按键布局完整保留，可随时切换回去。
- **新增「基岩版」触控方案**（默认开启，可关闭）：
  - 准星依然按十字准星绘制，不改变视角准星形态；
  - 单击即立即攻击（零延迟，不再等待双击判定窗口）；
  - 「双击屏幕攻击」默认关闭（原本默认开启，导致单击要等 240ms 判定）；
  - 放置 / 交互走屏幕右侧「使用」按钮；长按为持续破坏；
  - 关闭该方案后完整恢复经典键位与手势，原布局不受影响。
- 支持自定义按键布局编辑、手柄映射、键鼠外设与振动反馈；支持导入 / 导出键位布局（`.json`）。

### 界面、主题与个性化

- **PCL2 风格外壳**：顶栏为 5 个胶囊页签（启动 / 下载 / 互联 / 设置 / 更多），左侧列表 + 右侧卡片内容区，圆形 / 圆角卡片、折叠卡片、提示条、搜索框、进度条等控件按 PCL2 样式实现。
- **页签**：启动、下载、互联、设置、更多（子页含 帮助 / 百宝箱 / 反馈）。
- **设置页**（PCL 风格逐项还原 + 启动器自有项）：
  - 启动：内存、Java 参数、高级选项（G1GC 优化开关等）；
  - 界面 / 个性化：界面缩放、界面风格（「PCL2 原版（优化）」/「Is Minecraft 全透明液态玻璃」切换）、主题与背景、自定义主页、标题栏 Logo（默认 / 文字 / 图片 / 不显示）、隐藏入口（可隐藏版块或设置/更多子页，连点左上角 Logo 可临时查看）；
  - 控制、手柄、Java 管理、控制管理、插件管理；
  - 下载：最大线程数、下载源切换。
- **液态玻璃主题**：未装皮肤插件时默认应用——卡片、侧栏、顶栏、按钮、输入框使用玻璃表面（半透明、14 级模糊、28 折射、10 级模糊方向性高光与边缘辉光），能透出底层人物 / 自定义背景图；保留 PCL2 蓝色调色板与字体配色。装皮肤插件时优先使用插件皮肤。
- **自定义主页**：
  - 预设主页（「你知道吗？」本地 / 官网文案、Minecraft 新闻、简单主页、每日整合包推荐、皮肤、仪表盘、新闻速报等）；
  - 联网主页：支持直接填网页地址，也支持粘贴 GitHub 仓库地址自动识别其中的 `.xaml` 主页文件；
  - 本地主页：读取本地 PCL 主页文件；
  - PCL 主页 XAML 会转换为 HTML 在内置 WebView 中渲染，透明 WebView 透出自定义背景；主页内的按钮（启动游戏 / 下载 / 刷新等）与链接由启动器接管。
- **鼠标 / 触屏双友好**：鼠标悬停高亮；低缩放或矮窗口下弹窗正文可滚动、按钮固定底部。
- **分享接入**：支持从文件管理器 / 分享面板导入整合包、Mod、键位布局、资源包、光影包；无法识别类型时弹出「无法识别文件」提示（带小酒狐插画）。
- **应用图标**：采用 PCL 风格的狐狸图标。

### 加载动画与产品动画

从 Windows 版 PCL Clock 移植：

- **随机加载动画**（与 Windows `MyLoading` 同规则）：
  - 75% 概率随机播放三只小酒狐 GIF 之一（`look` / `deise` / `qidai`，220×220 原始帧）；
  - 25% 概率播放镐子挥动动画（几何按原版 60×47 盒子，镐子碎屑飞出）；
  - 用于各页加载卡片、启动游戏页、联机对话框等。
- **启动页加载画面**（重做）：60×47 加载动画等比放大 2.2 倍 + 420ms 淡入 / 0.86→1 缩放入场 + 波浪进度条 + 「正在加载」小字。
- **静态插画**：
  - `eat.png`（小酒狐抱文件）：用于「无法识别文件」等提示框；
  - `bao.png`：用于崩溃页；`R.drawable.*` 资源随包提供。
- **手机端动画优化**：
  - GIF 固定按 220×220 像素解码、关闭淡入淡出与硬件位图，不逐帧缩放、缓存键可复用；
  - 「自愈帧时钟」用 `withFrameNanos` 逐帧触发重绘，避免低端机丢帧后动画冻结；
  - 镐子碎屑位移改在绘制阶段读取动画值，动画期间零重组。

### 插件系统

启动器支持以 **独立 APK** 形式安装的插件（不加载插件 dex、不共享进程，启动器只读取其 `assets/zplugin/` 配置并用原生控件渲染）：

| 类型 | 标记 | 作用 |
|---|---|---|
| 资源插件 | `target: "minecraft"` + `files/` | 把文件树覆盖进游戏目录（模组、资源包、配置） |
| 皮肤插件 | `ui: "<标识>"` + `ui.json` | 换配色、圆角、玻璃渲染等外观 |
| 自带界面插件 | `entry: true` + `label` | 插件本身是独立 app，启动器提供首页胶囊入口 |

- 插件可往版块左栏追加条目、整块接管某个版块、通过 ContentProvider 提供版本列表 / 下载源等数据；
- 页面使用 JSON 协议描述（`pages.json`：`pages` / `sections` / `entries`、11 种积木与 9 种动作）；
- 安装判定：APK 内包含 `assets/zplugin/plugin.json`；
- 皮肤插件同一时间只生效一个；插件升级需版本 `versionCode` 递增才会重新解包。

### 百宝箱与实用工具

「更多 → 百宝箱」内提供：

- **今日人品**：趣味性的随机运势值；
- **清理存储 / 清理游戏垃圾**：清理缓存与无用文件；
- **千万别点**：彩蛋入口；
- **下载自定义文件**：使用内置多线程下载引擎下载任意 URL 文件，可选择保存目录、自动推断文件名。

### 下载管理与通知栏

- 下载 / 安装 / 整合包任务统一汇总在下载管理页：左栏显示总进度、合计下载速度、剩余文件数；任务列表显示每个子任务进度与实时速率（如「3.2 MiB/s」）。
- **任务保活服务**：下载期间以前台服务保活，并在常驻通知里实时刷新整体进度与速度（每 500ms 汇总一次，无变化不重复打扰；退到后台或锁屏也能看到）。
- 任务进度 / 阶段 / 速度为 `StateFlow`，界面实时刷新不卡死。
- 应用内「检查更新」读取版本清单（`latest_version_md.json`）与官网分流，更新弹窗常驻「从官网下载（若下载缓慢）」。

---

## 底层与技术栈

### 基于什么

| 层 | 采用 |
|---|---|
| 上游项目 | [Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2)（修改基线 2.8.1）／[PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher)（启动核心思想与原生运行库） |
| 界面参考 | [Plain Craft Launcher 2](https://github.com/Hex-Dragon/PCL2) 的版式与交互（仅参考，未使用其源代码） |
| 运行底座 | Android JVM 运行时 + LWJGL（Android 版） + JNA + 图形桥接 / 渲染器 |
| 开发语言 | **Kotlin**（主）+ Java（少量上游代码） |
| 界面框架 | **Jetpack Compose**（Material3）+ Navigation 3 |
| 图片 / GIF | Coil 3（Compose / GIF / SVG 扩展） |
| 网络 | OkHttp、Ktor Client（内容协商 + JSON 序列化） |
| 数据存储 | MMKV（配置 / 账户 / 设置）+ 标准文件目录（实例 / 存档 / 下载） |
| 其他 | Gson、kotlinx.coroutines、Apache Commons、XZ for Java、OpenNBT、Process Phoenix、Fishnet、sora-editor、skinview3d、StringFog、ByteHook、ANGLE、MobileGlues / SimpleFPEWrapper / NG-GL4ES / gl4es |

### 图形与渲染

- 集成多种渲染器选项（含 MobileGlues（原 MobileGlues 系）、NG-GL4ES / gl4es、ANGLE、Mesa 等桥接层），可在「版本设置 / 渲染器」中切换。
- 对 Sodium / Iris 等要求桌面 GL 3.3+ 的模组做自动兼容与提示。
- 启动时按设备屏幕把窗口刷新率提升到最高可用档位，减少高刷屏被锁 60 帧的情况。

### Java 与游戏启动

- 内置 / 可下载多版本 Java 运行时，按游戏版本要求自动选择；支持 Java 管理页安装与切换；
- 启动参数与 JVM 参数可在版本设置 / 全局设置中自定义；
- 启动前校验核心库、资源文件、Natives 解压等步骤；
- 支持在应用内查看 / 导出启动日志。

### 下载引擎

- 分段多线程：范围请求探测 → 按连接速度测速择优选路 → 动态分段；
- 断点续传、失败重试、自动换源；
- 支持 HTTP/HTTPS，兼容按连接限速的国内镜像 / 中转。

### 登录与认证

- **微软**：OAuth 2.0 设备码流程（Device Code Flow）；内置浏览器（WebView）打开授权页，支持清透明背景、检测「授权完成」页面自动收尾；登录失败可一键交系统浏览器。
- **外置登录**：authlib-injector 规范；支持读取站点元数据（`meta.serverName`、`meta.links.register`），自动补全 API Root；
- **离线**：本地生成离线 UUID 与玩家名；
- 登录状态与所选账户由 MMKV 持久化；切换账户/角色会同步皮肤。

### 三端互联协议

| 部分 | 做法 |
|---|---|
| 设备发现 | 局域网 UDP 广播 / 组播，携带设备名与 TCP 端口；同时支持手动添加 IP |
| 传输 | TCP 长连接，头部为文本协议 + Base64 编码的设备名 / 文件名，随后 64KB 块流式传输 |
| 握手确认 | 接收端弹窗，用户点「接收」回 `OK`，拒绝/超时回 `NO`；支持一定时间内同一设备自动接收 |
| 安全与健壮性 | 文件名清洗（去路径分隔符 / 控制字符、限长）、头部 16KB 上限、接收前比对剩余存储空间、60 秒读超时、失败自动删除半截文件 |
| 落盘 | 保存到「下载/PCLClock」，并通过 FileProvider 提供媒体 / 文件打开 |
| 公网中转（FRP） | 预留模块（界面锁死、编译期禁用），后续接入独立验证系统后开放 |

### 界面渲染与技术细节

- 顶栏 / 左栏 / 内容区 / 弹窗全部为 Compose 自绘，液态玻璃通过 `graphicsLayer` / `RenderEffect` 模糊 + 半透明表面实现；
- 自定义主页：PCL 主页 XAML → HTML 转换器 → `WebView.loadDataWithBaseURL` 渲染；内置 WebView 统一配置（JS、透明背景、清理网页白底、pclhome:// 内部事件拦截、http(s) 交系统浏览器）；
- WebView 安全：`allowUniversalAccessFromFileURLs = false`，仅保留本地主页读取本地资源所需的 `allowFileAccessFromFileURLs`。

---

## 项目架构

### 分层结构

```
┌──────────────────────────────────────────────────────────┐
│  界面层  ui/pcl2/（Compose 页面 + PCL 控件库）              │
│    PclShell（顶栏/左栏/内容） · pages（启动/下载/安装/设置…）  │
│    components（按钮/卡片/弹窗/加载动画）                     │
├──────────────────────────────────────────────────────────┤
│  数据/状态层  ui/pcl2/data/（外观 PclAppearance / 皮肤       │
│    PclSkinSettings / 预设 PclHomePresets / 远程文案）        │
│    PclRuntime（运行时状态） · 协程任务系统 TaskSystem        │
├──────────────────────────────────────────────────────────┤
│  业务层  game/（下载、安装、启动、渲染器、账号、插件管理）     │
│    game/download（分段引擎、镜像测速、安装器）                │
│    game/account（微软 / 外置 / 离线） · game/plugin（插件）    │
├──────────────────────────────────────────────────────────┤
│  系统/保活层  keepalive（前台服务 + 通知栏进度）              │
│    filemanager · provider（FileProvider / FolderProvider）  │
├──────────────────────────────────────────────────────────┤
│  原生 / 子模块  LWJGL · InputMap · LayerController ·        │
│    CardGrid · ColorPicker · Terracotta（联机）              │
└──────────────────────────────────────────────────────────┘
```

### 模块与目录

| 模块 / 路径 | 职责 |
|---|---|
| `ZalithLauncher/` | 启动器主模块（Gradle 模块名沿用上游，仅为路径名） |
| `…/ui/pcl2/PclShell.kt` | PCL2 外壳：顶栏页签、标题栏 Logo、左栏列表、页面栈导航 |
| `…/ui/pcl2/PclHomePages.kt` | 启动页（含游戏启动中界面、主页卡片） |
| `…/ui/pcl2/pages/` | 各版块页面：下载、安装、速度/任务、设置、更多、三端互联、FRP 预留页等 |
| `…/ui/pcl2/components/` | PCL 控件库：`PclControls`（按钮/进度/输入框）、`PclDialogs`（提示/选择弹窗）、`PclWindowsArt`（Windows 版动画与插画）、`PclBrowser`（内置 WebView）等 |
| `…/ui/pcl2/data/` | 界面数据层：`PclAppearance`（外观持久化）、`PclSkinSettings`（皮肤/隐藏入口/Logo）、`PclHomePresets`（主页预设）、`PclHomeLoader`（主页解析）、`PclRemoteContent`（远程文案）等 |
| `…/ui/pcl2/theme/` | 主题与调色板（PCL2 原版 / 液态玻璃主题） |
| `…/coroutine/` | `Task` / `TaskSystem`：统一协程任务，进度、阶段、速度均为 `StateFlow` |
| `…/game/download/` | 下载引擎（`SegmentedDownloader`、`DownloadStats`、镜像）、安装器、整合包装配等 |
| `…/game/version/` | 版本管理、加载器安装、启动导航、更新 |
| `…/game/launch/` | 启动流程与 `GameService` |
| `…/game/account/` | 微软正版、外置登录、离线账户 |
| `…/game/plugin/` | 插件识别与安装（`assets/zplugin/plugin.json`） |
| `…/game/control/` | 触控布局、键位、基岩版操作方案、外设 |
| `…/keepalive/` | 前台保活服务（下载 / 任务进度通知） |
| `…/filemanager/` | 内置文件管理器（独立进程） |
| `…/provider/` | `FileProvider`、`FolderProvider`（文档提供者） |
| `…/upgrade/` | 更新检查与来源探测 |
| `CardGrid/` `ColorPicker/` `InputMap/` `LayerController/` `LWJGL/` `Terracotta/` | 渲染、颜色选择、输入映射、触控层、LWJGL 适配、联机（VPN 隧道）等子模块 |
| `docs/PLUGIN_GUIDE.md` | 插件开发指南 |
| `docs/THIRD_PARTY.md` | 第三方组件与许可清单 |

### 关键设计

- **单 Activity + Compose**：`SplashActivity` → `Pcl2Activity`（PCL2 界面）/ `MainActivity`（原生 Material 界面，保留）；游戏进程在 `:game` 独立进程；
- **任务系统**：所有耗时操作（下载、安装、导入、解压、校验）统一由 `TaskSystem` 调度，`Task` 暴露 `progress` / `stage` / `message` / `rateBytesPerSec` 等 `StateFlow`，界面与保活通知直接订阅；
- **设置持久化**：`PclAppearance` / `PclSkinSettings` 等以 MMKV 存键值，变更后即时生效并 `persist()` 写入；
- **状态与界面分离**：`PclRuntime` 承载运行时数据，页面只读状态、发事件；UI 字符串与外链集中在 `PclStrings`；
- **签名与标识**：`applicationId` 为 `com.pclclock.launcher`；内部 `launcher_name` 与存储目录标识不随显示名变化，避免破坏用户数据。

---

## 插件开发协议

- **插件是什么**：普通 APK，包内带 `assets/zplugin/plugin.json` 即被识别；启动器不加载其代码。
- **开放契约**（稳定项）：
  - 清单 `plugin.json`：`name` / `version` / `author` / `description` / `target` / `enabled` / `ui` / `entry` / `label`；
  - `pages.json`：`pages`（`id` / `title` / `left` / `blocks` / `footer` / `layout`）、`sections`（整块接管版块）、`entries`（往左栏加条目，`position`、`display: content` 主栏显示）；
  - 积木 11 种（title、text、card、button、switch、status、version_collection 等）；动作 9 种（`page` / `launch` / `open` / `copy` / `install` / `status` / `app` / `app_info` 等，白名单执行）；
  - ContentProvider 数据通道：`content://<包名>.pclplugin` 的 `call(method, arg)` 返回 `Bundle.json`；
  - 升级判定：插件 APK 的 `versionCode` 递增才重新解包；
  - 插件升级 `versionCode` 变化后立即热加载页面配置。

（详细字段、最小示例与排错见仓库的插件开发文档；当前公开仓库暂未上传源代码与文档。）

---

## 性能与体验细节

- **帧率 / 启动优化**：G1GC 低停顿启动参数 + 高刷新率窗口；加载动画中使用 `graphicsLayer` 绘制阶段读值、避免逐帧重组；
- **GIF 播放优化**：原始像素解码 + 固定缓存键 + 自愈帧时钟；
- **下载性能**：32 并发分段、连接测速择优、大文件流式写盘并定期 `fd.sync`（不爆内存）；
- **高速接收**：接收端 64KB 缓冲流式落盘，每 512KB 才上报一次进度，避免刷爆主线程消息队列；
- **低内存占用**：接收与发送均流式处理；整合包导入失败自动清理不完整版本；
- **界面流畅**：页签切换 / 卡片展开使用 Compose 动画，滚动 / 懒加载列表；`PclLoading` 不阻塞主线程（`LaunchedEffect` + IO）；
- **状态提示**：全局 `PclHintHost` 提示条 + 必须点击的 `PclNoticeDialog`（重要失败不再一闪而过）。

---

## 兼容性与已知限制

- **仅支持 Android**（minSdk 26 / targetSdk 34）；iOS / 桌面端不在范围内；
- 需要设备支持 OpenGL ES 3.0 及以上（部分渲染器可能需要更高规格；不支持时换渲染器或设备）；
- 微软登录需要配置 OAuth Client ID（可在应用内填写；未配置时离线登录与外置登录仍可用）；
- CurseForge 官方接口需要 `x-api-key`，未配置时使用镜像源；
- 皮肤插件同一时间只生效一个；插件升级必须 `versionCode` 递增；
- 三端互联目前面向安装本启动器 / PCL Clock 的设备，PC 端需 PCL Clock 配套；
- 公网中转（FRP）未开放（界面入口隐藏、编译期锁死）；
- 应用包名为 `com.pclclock.launcher`，与更早的旧包名 / 旧签名版本不能直接覆盖安装（存档在公共存储不受影响）；
- 本版本为内部 / 测试性质构建，部分功能（如界面风格切换、隐藏入口）为实验性。

---

## 基本信息

| 项 | 值 |
|---|---|
| 名称 | Is Minecraft |
| 类型 | Android Minecraft: Java Edition 启动器 |
| 当前版本 | 1.27.0（versionCode 12700） |
| 平台 | Android 8.0+（minSdk 26），targetSdk 34 |
| 应用包名 | `com.pclclock.launcher` |
| 构建环境 | Gradle 9.5、JDK 21、Android SDK 37（build-tools 37.0.0）、NDK 25 |
| 许可证 | GNU GPLv3 |
| 仓库 | <https://github.com/klnalortk/Is-Minecraft> |

---

## 声明

1. **修改版声明**：本项目基于 Zalith Launcher 2 修改而来，**不是** Zalith Launcher 2 的官方版本，与其作者及贡献者无隶属关系，亦未获其背书。项目按 **GNU 通用公共许可证第 3 版（GPLv3）** 分发；上游版权归 MovTery 及贡献者所有，各文件原有的版权与许可声明以该文件为准。
2. **PCL2 声明**：界面仅参照 Plain Craft Launcher 2 的版式与交互重新实现，未使用其源代码；`Zalith Launcher`、`Zalith Launcher 2`、`Plain Craft Launcher`、`PCL2` 等名称与标识归各自权利人所有，本项目仅在「基于谁 / 参考谁」的意义上提及，不代表任何关联或背书。
3. **Minecraft 声明**：Minecraft 是 Mojang Studios / Microsoft 的商标。本项目与 Mojang、Microsoft 无关联、未获其背书；安装包不包含任何 Mojang 的游戏资产、不绕过正版验证，仅作为本地启动与管理工具。
4. **与 PCL Clock 的关系**：PCL Clock 是 Windows 端的独立软件，本项目与其配合使用（三端互联、局域网互传等）体验更佳，但二者各自独立维护、互不隶属。
5. **仓库现状**：本仓库目前仅包含本说明文档，**源代码与安装包尚未上传**，后续视情况公开；任何非本仓库 / 官方渠道发布的安装包请谨慎对待。
6. **第三方组件**：项目使用了大量开源组件（AndroidX、Kotlin、Coil、OkHttp、Ktor、MMKV、LWJGL、ANGLE、MobileGlues / NG-GL4ES / gl4es、Mesa、sora-editor、skinview3d 等），其版权与许可归各自作者所有，使用受各自许可证约束。
7. **无担保**：本软件按「现状」提供，在适用法律允许的范围内不附带任何明示或默示担保；使用本软件产生的风险由使用者自行承担。

---

## 致谢

感谢 [Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2)、
[PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher)、
[Plain Craft Launcher 2](https://github.com/Hex-Dragon/PCL2) 以及所有上游依赖与开源组件的作者。

以及 Windows 端 **PCL Clock** —— 与 Is Minecraft 联动使用更佳。