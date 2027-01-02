# Is Minecraft Launcher

> 该仓库与 PCL Clock 联动使用更佳。

**Is Minecraft Launcher** 是一款面向 Android 设备的 **Minecraft: Java Edition** 启动器。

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
| 长什么样 | 定制风格界面（顶栏胶囊页签 + 左栏列表 + 右侧卡片内容区）＋液态玻璃质感 |
| 怎么跑起来 | 内置 JVM / LWJGL / 图形桥接，在手机上运行 Java 版游戏 |
| 差异化 | 定制界面与液态玻璃主题、三端互联局域网直传、仿手机版的触控操作方案、Windows 版加载动画移植 |
| 和谁搭配 | Windows 端 **PCL Clock**（联动使用更佳） |

---

## 功能详解

### 启动与实例管理

- **版本与实例**：版本列表支持重命名、删除、重置版本配置；每个实例保存独立的版本设置（渲染器、内存、Java 参数、窗口大小等），并支持按版本隔离存档 / Mod。
- **版本安装**：支持原版游戏，以及 Fabric / Quilt（fabriclike）、Forge / NeoForge（forgelike）、OptiFine、Cleanroom 等加载器的安装。
- **实例面板**：概览、设置、存档、截图、Mod 管理、资源包、光影包、投影原理图、服务器、导出整合包。
- **启动流程**：启动时先进入准备与加载界面；游戏异常退出会进入崩溃页，给出「疑似原因（日志尾部）」与日志入口，而不是无声退出。
- **启动日志**：默认主页会显示启动日志；游戏内可开启日志输出与「自动显示日志（直到游戏开始渲染）」。
- **性能相关设置**：
  - 「设置 → 启动 → 高级选项」提供 **「自动附加性能优化 JVM 参数（推荐）」**（默认开启）：当用户没有自行在 JVM 参数里写任何 `-XX:` 时，自动追加一套面向手机的 G1GC 低暂停参数（`MaxGCPauseMillis=50`、`G1HeapRegionSize` 按堆自适应 4M/8M/16M）以及 **`-XX:+UseStringDeduplication`**（模组多时大量重复的注册名/语言键字符串只保留一份，压低堆占用）与 **GC 线程上限**（`ParallelGCThreads` 最多 4、`ConcGCThreads` 取一半，避免多核手机发热降频）；自己写了 `-XX:` 参数则以用户为准，不会叠加；
  - 渲染器设置中提供 **请求最高刷新率**（默认开启）：启动时把显示模式切到同分辨率下刷新率最高的档位，避免高刷屏被锁在 60Hz。

### 下载与安装

- **高速下载引擎**：分段多线程下载，默认 **32 条并发连接**，可在「设置 → 下载 → 最大线程数」调整。
- **智能选路**：探测服务器是否支持范围请求，按连接实测速度择优、动态拆分分段；下载源可选自动 / 官方 / 镜像（内置 BMCLAPI 等镜像，并带下载源测速探针）。
- **下载内容**：
  - 游戏本体与各类加载器；
  - 资源平台：Mod、整合包、存档、资源包、光影包；
  - 平台支持 **Modrinth** 与 **CurseForge**（CurseForge 支持 MCIM 镜像；未配置 CurseForge API Key 时走镜像）。
- **整合包**：本地导入、系统分享 / 文件管理器直接打开接入（**ZIP / 7Z / RAR 自动识别并解压**；ZIP 兼容 Windows 反斜杠路径与 GBK 中文文件名；自动忽略 `__MACOSX` / 体积标记并识别外层包裹文件夹）、安装前自定义版本名、失败自动清理不完整版本；从外部打开 ZIP 时自动判断整合包 / 资源包 / 光影包；实例面板支持导出整合包。
- **资源详情页**：支持多级页面栈（从资源详情进入「必要前置资源」，返回逐层退回）。

### 登录与账户

- **离线账户**：无需联网即可使用。
- **微软正版验证**：OAuth 2.0 设备码授权流程，**内置公开的微软公共客户端 ID，开箱即用**，不用再自己注册 Azure 应用或手填 ID；点「正版验证」自动获取设备码并复制到剪贴板，用系统浏览器 / 内置浏览器输码授权，回来后自动完成登录并保存账号；用户仍可在应用内覆盖成自己的 Client ID。
- **第三方认证（外置登录）**：支持 authlib-injector 规范；新建账户时先选认证服务器（内置 LittleSkin 预设、用过的服务器会记住，也可手动输入地址）；只填站点首页时会自动尝试补 `/api/yggdrasil`；读取站点 `meta.serverName` / `meta.links.register` 显示站点名与注册链接。
- **多账户与角色**：可保存多个账户并切换角色 / 皮肤；认证返回 403 时尝试一次会话恢复。
- 登录态与设置由 MMKV 持久化。

### 三端互联

不经过网页端、不依赖外网，在同一 Wi-Fi 下直接收发文件（手机与电脑，或两台手机）：

- **自动发现**：局域网 UDP 广播发现（端口 47821），同时带组播锁保证部分机型上广播能正常收发；对方以 `PCLCLOCK` 报文携带设备名、TCP 端口与平台。
- **手动添加**：路由器开启 AP 隔离等导致搜不到时，可手动填写对方 IP 添加设备。
- **发送文件**：
  - 支持一次多选 / 追加多个文件，显示文件列表与总大小；
  - 可点单个设备发送，也可「发给全部在线设备」；
  - 文件流式发送，不整份读入内存；进度带实时速率。
- **接收文件**：
  - 对端发来请求时弹窗询问「接收 / 拒绝 / 都收下」；「都收下」在 10 分钟内自动接收同一设备后续文件（批量传文件不用逐个点）；
  - 接收前校验本机剩余存储空间，空间不足直接拒收并记录原因；
  - 接收先写入应用专属暂存目录，完成后发布到系统「下载/Is Minecraft」，可在传输记录里打开；
  - 文件名做清洗（去路径分隔符、控制字符、长度截断），协议头有大小上限，避免异常数据；
  - 60 秒确认 / 读超时，避免对端掉线后一直挂起。
- **传输记录**：记录每笔传输的发送方、大小、保存位置与成功 / 失败状态。

### 游戏内触控与操作方案

- **经典 Java 操作**完整保留：原有触控按键、手势、虚拟按键布局与键位排布不受影响。
- **控制管理 / 手柄设置**：键位布局可导入、导出、管理；独立的手柄设置页。

### 界面、主题与个性化

- **定制外壳**：顶栏 5 个胶囊页签（启动 / 下载 / 互联 / 设置 / 更多），左侧列表 + 右侧卡片内容区；圆形 / 圆角卡片、折叠卡片、提示条、搜索框、进度条等控件统一为 Is Minecraft Launcher 定制样式。
- **更多**：帮助 / 百宝箱 / 反馈。
- **设置**（9 个子页）：
  - 游戏、联机、个性化、启动；
  - 控制设置（含操作方案、手势控制、虚拟鼠标、渲染器等）、手柄设置、Java 管理、控制管理、插件管理。
- **个性化**：
  - 主题与界面风格：「Is Minecraft Launcher 全透明液态玻璃」与「原版风格（优化）」可切换（默认液态玻璃；装了皮肤插件时优先使用插件皮肤）；
  - 背景图片、背景音乐、动态背景声音；
  - 标题栏 Logo：默认（应用图标 + Is Minecraft Launcher 字标）/ 文本 / 图片 / 无，文本可自定义、可居左；
  - 功能隐藏：可隐藏顶部版块以及设置 / 更多的子页面；隐藏后连点左上角程序名可临时显示被隐藏入口（到期自动恢复隐藏）；
  - 界面缩放；
  - 主页设置（见下）。
- **液态玻璃主题**：未装皮肤插件时默认应用——卡片、侧栏、顶栏、按钮、输入框使用玻璃表面（半透明、模糊、折射与方向性高光、边缘辉光），能透出底层背景图；保留蓝色调色板与彩色渐变字体。
- **彩色渐变字体**：复刻 Windows 端 PCL Clock 的全局文字渐变（玫红 #D61F8F → 紫 #6D3CF0 → 青蓝 #0891B2），应用内文字统一使用该渐变画刷。
- **自定义主页**（替换启动页右侧整块内容，左边账户 / 版本面板不变）：
  - 五种模式：默认（提示条 +「你知道吗」+ 启动日志）、空白、预设、本地文件、联网；
  - 预设主页包括：「你知道吗？」、Minecraft 新闻、简单主页、每日整合包推荐、Minecraft 皮肤推荐、OpenBMCLAPI 仪表盘 Lite、主页市场、新闻速报、新功能说明书、OpenMCIM 仪表盘、杂志主页、GitHub 仪表盘、Minecraft 更新摘要等；
  - 本地模式：选择本地主页文件；
  - 联网模式：填网页地址或主页 XAML 地址；直接粘贴 GitHub 仓库地址时会自动在仓库根目录寻找 `.xaml` 主页文件并下载转换（找不到会给出明确错误页，而不是把 GitHub 网页塞进主页）；
  - 主页 XAML 会转换为 HTML 在内置 WebView 中渲染，透明 WebView 透出自定义背景；主页内的按钮与链接由启动器接管（`pclhome://` 事件拦截，外部链接交系统浏览器）。
- **分享接入**：支持从文件管理器 / 分享面板导入整合包、Mod、键位布局、资源包、光影包；外部打开时自动识别内容（ZIP 内带整合包清单直接按整合包处理，资源包 / 光影包再选目标实例）；大文件缓存改到后台线程并校验空间；无法识别类型时弹出「无法识别文件」提示（带小酒狐插画）。

### 加载动画与产品动画

从 Windows 版 PCL Clock 移植：

- **随机加载动画**（与 Windows `MyLoading` 同规则）：
  - 75% 概率随机播放三只小酒狐 GIF 之一（`look` / `deise` / `qidai`，220×220 原始帧）；
  - 25% 概率播放镐子挥动动画（几何按原版 60×47 盒子，镐子碎屑飞出）；
  - 用于各页加载卡片、启动游戏页、联机对话框等。
- **启动页加载画面**：60×47 加载动画等比放大 2.2 倍 + 420ms 淡入 / 0.86→1 缩放入场 + 波浪进度条 + 「正在加载」小字。
- **静态插画**：
  - `eat.png`（小酒狐抱文件）：用于「无法识别文件」等提示框；
  - `bao.png`：用于崩溃页。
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
- 皮肤插件同一时间只生效一个；插件升级需 `versionCode` 递增才会重新解包；页面配置支持热加载；
- 渲染器也以插件形式扩展（`RendererPlugin`）。

### 百宝箱与实用工具

「更多 → 百宝箱」内提供（本页为按 PCL2 版式在 Android 上重新实现）：

- **今日人品**：纯本地随机运势彩蛋；
- **清理存储**：清理启动器缓存目录；
- **清理游戏垃圾**：只清游戏目录里公认的垃圾（崩溃报告 `crash-reports`、轮转日志、`hs_err` 转储等）；
- **千万别点**：整扇窗口的恶搞彩蛋；
- **下载自定义文件**：用启动器自带的多线程下载引擎下载任意 URL 文件，可填保存目录与文件名。

### 下载管理与通知栏

- 下载 / 安装 / 整合包任务统一汇总：左栏显示总进度、合计下载速度、剩余文件数；任务列表显示每个子任务进度与实时速率（如「3.2 MiB/s」）。
- **任务保活服务**：下载期间以前台服务保活，并在常驻通知里实时刷新整体进度与速度（每 500ms 汇总一次，无变化不重复打扰；退到后台或锁屏也能看到）。
- 任务进度 / 阶段 / 速度为 `StateFlow`，界面实时刷新。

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
| 其他 | Gson、kotlinx.coroutines、Apache Commons、XZ for Java、OpenNBT、Process Phoenix、Fishnet、sora-editor、skinview3d、StringFog、ByteHook、ANGLE、MobileGL / SimpleFPEWrapper / NG-GL4ES / gl4es、Mesa |

### 图形与渲染

- 内置多种渲染器：**MobileGlues、MobileGL、GL4ES、Krypton Wrapper、Kopper Zink、VirGLRenderer、Freedreno (Adreno)、Panfrost (Mali)**，并可通过渲染器插件扩展（如 NG-GL4ES）；可在「设置 → 控制设置 → 渲染器」与版本设置中切换。
- 随仓库携带的上游预编译图形组件：`MobileGlues-release.aar`、`SimpleFPEWrapper-release.aar`、`libMobileGL.so`（与 Zalith Launcher 2 2.8.1 源码包逐字节一致，许可 LGPL 2.1 / 3.0）。
- 启动时按「请求最高刷新率」设置把窗口切到最高刷新率档位，减少高刷屏被锁 60 帧的情况。

### Java 与游戏启动

- Java 管理页可安装 / 管理多个 Java 运行时，启动时按游戏版本要求选择；
- 启动参数与 JVM 参数可在版本设置 / 全局设置中自定义；
- 启动前完成核心库、资源文件、Natives 解压等准备步骤；
- 游戏内提供日志输出（可调字体大小与刷新间隔），崩溃页展示日志尾部疑似原因。

### 下载引擎

- 分段多线程：范围请求探测 → 按连接速度测速择优选路 → 动态分段；
- 支持镜像测速探针与「游戏内容下载源」自动 / 官方 / 镜像切换；
- 支持大文件流式写盘（定期 `fd.sync`）。

### 登录与认证

- **微软**：OAuth 2.0 设备码流程（Device Code Flow）；内置浏览器（WebView）打开授权页，检测「授权完成」页面自动收尾；登录失败可一键交系统浏览器。
- **外置登录**：authlib-injector 规范；自动补全 API Root，读取站点元数据（`meta.serverName`、`meta.links.register`）。
- **离线**：本地生成离线 UUID 与玩家名。
- 登录状态与所选账户由 MMKV 持久化；切换账户 / 角色会同步皮肤。

### 三端互联协议

| 部分 | 做法 |
|---|---|
| 设备发现 | UDP 47821 广播，每 2 秒发送 `PCLCLOCK\|1\|名称\|47822\|本机IP\|android\|实例号`，同时监听其他设备的广播；带 Wi-Fi 组播锁；也支持手动添加 IP |
| 传输 | TCP 47822；请求头 `PCLCLOCK\|b64(发送者)\|b64(文件名)\|字节数\n`，随后按 64KB 块流式传输 |
| 握手确认 | 接收端弹窗，用户点「接收」回 `OK`，拒绝 / 超时回 `NO`；60 秒内无响应判超时；同一发送者「都收下」后 10 分钟内自动放行 |
| 安全与健壮性 | 文件名清洗（去路径分隔符 / 控制字符、限长）、协议头长度上限、接收前比对剩余存储空间、60 秒读超时 |
| 落盘 | 先写应用专属暂存目录，完成后经 MediaStore 发布到系统「下载/Is Minecraft」；失败回退到应用私有下载目录 |

### 界面渲染与技术细节

- 顶栏 / 左栏 / 内容区 / 弹窗全部为 Compose 自绘，液态玻璃通过 `graphicsLayer` / `RenderEffect` 模糊 + 半透明表面实现；
- 自定义主页：主页 XAML → HTML 转换器 → `WebView.loadDataWithBaseURL` 渲染；内置 WebView 统一配置（JS、透明背景、清理网页白底、`pclhome://` 内部事件拦截、http(s) 交系统浏览器）；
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
│    PclSkinSettings / 预设 PclHomePreset / 远程文案）         │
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
│    CardGrid · ColorPicker                                   │
└──────────────────────────────────────────────────────────┘
```

### 模块与目录

| 模块 / 路径 | 职责 |
|---|---|
| `ZalithLauncher/` | 启动器主模块（Gradle 模块名沿用上游，仅为路径名） |
| `…/ui/pcl2/PclShell.kt` | PCL2 外壳：顶栏页签、标题栏 Logo、左栏列表、页面栈导航 |
| `…/ui/pcl2/PclHomePages.kt` | 启动页（含游戏启动中界面、主页卡片、账户与版本面板） |
| `…/ui/pcl2/pages/` | 各版块页面：版本/实例（`PclInstancePages`）、下载与任务（`PclSectionPages`、`PclSpeedPages`）、设置（`PclSetupPages`、`PclSetupExtraPages`）、更多（`PclOtherPages`）、三端互联（`PclLanTransferPage`）、资源详情（`PclResourceDetailPage`）、插件页（`PclPluginPage` / `PclPluginPageHost`）等 |
| `…/ui/pcl2/components/` | PCL 控件库：`PclControls`（按钮/卡片/进度/输入框）、`PclDialogs`（提示/选择弹窗）、`PclWindowsArt`（Windows 版动画与插画）、`PclBrowser`（内置 WebView）等 |
| `…/ui/pcl2/data/` | 界面数据层：`PclAppearance`（外观持久化）、`PclSkinSettings`（皮肤/隐藏入口/Logo）、`PclHomePreset`（主页预设）、`PclHomeLoader`（主页解析）、`PclHomeXaml`（XAML → HTML）、`PclRemoteContent`（远程文案）、`PclRuntime`、`PclSettings`、`PclThemeState` 等 |
| `…/ui/pcl2/glass/`、`…/ui/pcl2/theme/` | 液态玻璃渲染组件与主题调色板 |
| `…/ui/pcl2/PclExternalImport.kt` | 分享 / 用启动器打开的外部导入落点（整合包、Mod、键位等） |
| `…/ui/pcl2/editor/` | 文本 / 配置编辑器界面（基于 sora-editor） |
| `…/setting/AllSettings.kt` | 全部启动器设置项（含「自动附加性能优化 JVM 参数」「请求最高刷新率」等） |
| `…/coroutine/` | `Task` / `TaskSystem`：统一协程任务，进度、阶段、速度均为 `StateFlow` |
| `…/game/download/` | 下载引擎（`SegmentedDownloader`、`DownloadStats`、分段与镜像）、安装器、整合包装配等 |
| `…/game/addons/modloader/` | 加载器安装：`fabriclike`（Fabric/Quilt）、`forgelike`（Forge/NeoForge）、`optifine`、`cleanroom`、`modlike` |
| `…/game/renderer/`、`…/game/plugin/renderer/` | 渲染器实现与渲染器插件管理 |
| `…/game/account/` | 微软正版、外置登录、离线账户 |
| `…/game/plugin/` | 启动器插件识别与安装（`assets/zplugin/plugin.json`） |
| `…/game/control/` | 触控布局、键位布局管理（`ControlManager`） |
| `…/keepalive/` | 前台保活服务（下载 / 任务进度通知） |
| `…/filemanager/` | 内置文件管理器（独立进程） |
| `…/provider/` | `FileProvider`、`FolderProvider`（文档提供者） |
| `…/upgrade/` | 版本升级相关逻辑 |
| `CardGrid/` `ColorPicker/` `InputMap/` `LayerController/` `LWJGL/` `Terracotta/` | 卡片容器、颜色选择、输入映射、触控层、LWJGL 适配、联机隧道等子模块 |
| `docs/PLUGIN_GUIDE.md` | 插件开发指南 |
| `docs/THIRD_PARTY.md` | 第三方组件与许可清单 |

### 关键设计

- **单 Activity + Compose**：`SplashActivity` → `Pcl2Activity`（PCL2 界面）/ `MainActivity`（原生 Material 界面，保留）；游戏进程在独立进程运行；
- **任务系统**：所有耗时操作（下载、安装、导入、解压、校验）统一由 `TaskSystem` 调度，`Task` 暴露 `progress` / `stage` / `message` / `rateBytesPerSec` 等 `StateFlow`，界面与保活通知直接订阅；
- **设置持久化**：`PclAppearance` / `PclSkinSettings` 等以 MMKV 存键值，变更后即时生效并 `persist()` 写入；
- **状态与界面分离**：`PclRuntime` 承载运行时数据，页面只读状态、发事件；UI 字符串集中在 `PclStrings`；
- **签名与标识**：`applicationId` 为 `com.isminecraft.launcher`（与旧版 PCL Clock 的 `com.pclclock.launcher` 区分，可同时安装、互不冲突）；桌面名称与显示名就是 **Is Minecraft Launcher**，不带任何前缀；内部 `launcher_name` 与存储目录标识不随显示名变化。

---

## 插件开发协议

- **插件是什么**：普通 APK，包内带 `assets/zplugin/plugin.json` 即被识别；启动器不加载其代码。
- **开放契约**（稳定项）：
  - 清单 `plugin.json`：`name` / `version` / `author` / `description` / `target` / `enabled` / `ui` / `entry` / `label`；
  - `pages.json`：`pages`（`id` / `title` / `left` / `blocks` / `footer` / `layout`）、`sections`（整块接管版块）、`entries`（往左栏加条目，`position`、`display: content` 主栏显示）；
  - 积木 11 种（title、text、card、button、switch、status、version_collection 等）；动作 9 种（`page` / `launch` / `open` / `copy` / `install` / `status` / `app` / `app_info` 等，白名单执行）；
  - ContentProvider 数据通道：`content://<包名>.pclplugin` 的 `call(method, arg)` 返回 `Bundle.json`；
  - 升级判定：插件 APK 的 `versionCode` 递增才重新解包；插件升级 `versionCode` 变化后重读页面配置，无需重启；
  - 目录结构：`assets/zplugin/` 下 `plugin.json`（必需）、`pages.json`、`ui.json`、`files/`、`res/`（可选）。

（详细字段、最小示例与排错见工程内的 `docs/PLUGIN_GUIDE.md`；当前公开仓库暂未上传源代码与文档。）

---

## 性能与体验细节

- **帧率 / 启动优化**：自动 G1GC 低停顿参数（默认开启，`G1HeapRegionSize` 按分配堆大小自适应 4M / 8M / 16M，小内存机追加直接内存上限）+ 模组减负（`-XX:+UseStringDeduplication` 字符串去重、`ParallelGCThreads` / `ConcGCThreads` 按 CPU 自适应封顶，减少小核争抢与发热降频）+ 请求最高刷新率（默认开启）；启动时补充 `-Djava.io.tmpdir`（应用缓存目录）、`-Dfile.encoding=UTF-8`，并为原生库设置 `MALLOC_ARENA_MAX=2`、`MESA_DISK_CACHE_SINGLE_FILE=1`；加载动画中使用 `graphicsLayer` 绘制阶段读值、避免逐帧重组；
- **启动器更新**：统一为 Windows 端 PCL Clock 的签名更新链路——从 GitHub 仓库获取 `update-android.json` 并用内置公钥验签（ECDSA P-256，KeyId `pclclock-2026a`）→ 下载 APK（GitHub Releases 与 ghfast.top / gh-proxy.com / ghproxy.net / gh-proxy.org 镜像回退）→ 校验文件大小、SHA-256 与 APK 签名证书（Is Minecraft Launcher 发布证书）→ 询问是否安装（是→跳系统安装；否→提示安装包仍在下载目录 `Download/Is Minecraft`）；
- **GIF 播放优化**：原始像素解码 + 固定缓存键 + 自愈帧时钟；
- **下载性能**：32 并发分段、连接测速择优、大文件流式写盘并定期 `fd.sync`；
- **高速接收**：接收端 64KB 缓冲流式落盘，每 512KB 才上报一次进度，避免刷爆主线程消息队列；
- **低内存占用**：接收与发送均流式处理；整合包导入失败自动清理不完整版本；
- **界面流畅**：页签切换 / 卡片展开使用 Compose 动画，滚动 / 懒加载列表；`PclLoading` 在 IO 线程做耗时工作，不阻塞主线程；
- **品牌统一（1.27.3）**：标题栏改为应用图标 + Is Minecraft Launcher 字标，界面可见的设置、关于、主页预设、互联与更新提示文案中不再出现 PCL 字样；互联接收文件保存到「下载/Is Minecraft」，顶栏 Logo 设置里的「图片」未选图时回退为应用图标；
- **品牌与体验更新（1.27.4）**：程序显示名改为 **Is Minecraft Launcher**，标题栏图标右侧显示同名文字，仓库同步改为 `Is-Minecraft-Launcher`；PCL2 界面内所有普通文本统一使用玫红 → 紫 → 青蓝的彩色渐变字（顶栏纯白页签与纯白前景文字保留白色以保证可读性）；启动页账户区改为贴顶排列，消除头像上方的大块突兀空白；退出 / 崩溃页复用主界面的主题初始化、壁纸与液态玻璃底片，标题栏与卡片按钮不再切回蓝标题栏旧样式；
- **状态提示**：全局 `PclHintHost` 提示条 + 需要手动确认的 `PclNoticeDialog`（重要失败不再一闪而过）。

---

## 兼容性与已知限制

- **仅支持 Android**（minSdk 26 / targetSdk 34）；iOS / 桌面端不在范围内；
- 需要设备支持 OpenGL ES 3.0 及以上（不同渲染器要求不同，不支持时可切换渲染器或设备）；
- 微软正版登录已内置公开的公共客户端 ID，开箱即用；也支持在应用内覆盖成自己的 OAuth Client ID，离线登录与外置登录始终可用；
- 微软正版登录使用内置公共客户端 ID 时，微软授权完成页显示的是该公共应用注册名「Prism Launcher」；如需显示「Is Minecraft Launcher」，需要在 Azure 注册自有应用（公共客户端流）并把 Application (client) ID 配置为登录 Client ID；
- CurseForge 官方接口需要 `x-api-key`，未配置时使用镜像源；
- 皮肤插件同一时间只生效一个；插件升级必须 `versionCode` 递增；
- 三端互联面向同一局域网内的设备，PC 端需 PCL Clock 配套；

---

## 更新与网络供给

- **更新清单**：<https://raw.githubusercontent.com/klnalortk/Is-Minecraft-Launcher/main/update-android.json>（仓库 `klnalortk/Is-Minecraft-Launcher` 的 `main` 分支）；
- **清单校验**：带签名的 JSON（`updateProtocol = 2`，ECDSA P-256，`keyId = pclclock-2026a`），客户端内置更新公钥验签，签名不通过直接拒绝；
- **安装包校验**：下载完成后校验 `fileSize`、`sha256`，并解析 APK 验证包名与签名证书（固定为 Is Minecraft Launcher 发布证书 SHA-256 `cdc36ca3…060c10`）；
- **网络回退**：清单直连失败时回退 jsDelivr CDN 与 ghfast.top / gh-proxy.com / ghproxy.net / gh-proxy.org 镜像；安装包在 GitHub Releases 直连失败时按同一组镜像前缀回退；
- **安装包落点**：校验通过后复制到公共下载目录 `Download/Is Minecraft/`，再询问是否安装。

---
## 基本信息

| 项 | 值 |
|---|---|
| 名称 | Is Minecraft Launcher |
| 类型 | Android Minecraft: Java Edition 启动器 |
| 当前版本 | 1.27.4（versionCode 12704） |
| 平台 | Android 8.0+（minSdk 26），targetSdk 34 |
| 应用包名 | `com.isminecraft.launcher`（与旧版 PCL Clock 并存，不冲突） |
| 构建环境 | Gradle 9.5、JDK 21、Android SDK 37（build-tools 37.0.0）、NDK 25 |
| 许可证 | GNU GPLv3 |
| 仓库 | <https://github.com/klnalortk/Is-Minecraft-Launcher> |

---

## 声明

1. **修改版声明**：本项目基于 Zalith Launcher 2 修改而来，**不是** Zalith Launcher 2 的官方版本，与其作者及贡献者无隶属关系，亦未获其背书。项目按 **GNU 通用公共许可证第 3 版（GPLv3）** 分发；上游版权归 MovTery 及贡献者所有，各文件原有的版权与许可声明以该文件为准。
2. **PCL2 声明**：界面仅参照 Plain Craft Launcher 2 的版式与交互重新实现，未使用其源代码；`Zalith Launcher`、`Zalith Launcher 2`、`Plain Craft Launcher`、`PCL2` 等名称与标识归各自权利人所有，本项目仅在「基于谁 / 参考谁」的意义上提及，不代表任何关联或背书。
3. **Minecraft 声明**：Minecraft 是 Mojang Studios / Microsoft 的商标。本项目与 Mojang、Microsoft 无关联、未获其背书；安装包不包含任何 Mojang 的游戏资产、不绕过正版验证，仅作为本地启动与管理工具。
4. **与 PCL Clock 的关系**：PCL Clock 是 Windows 端的独立软件，本项目与其配合使用（三端互联、局域网互传等）体验更佳，但二者各自独立维护、互不隶属。
5. **仓库现状**：本仓库目前仅包含本说明文档与更新清单，**源代码与安装包尚未上传**；任何非官方渠道发布的安装包请谨慎对待。
6. **第三方组件**：项目使用了大量开源组件（AndroidX、Kotlin、Coil、OkHttp、Ktor、MMKV、LWJGL、ANGLE、MobileGL、MobileGlues、SimpleFPEWrapper、NG-GL4ES、gl4es、Mesa、sora-editor、skinview3d 等），其版权与许可归各自作者所有，使用受各自许可证约束；完整清单见工程内 `docs/THIRD_PARTY.md`。
7. **无担保**：本软件按「现状」提供，在适用法律允许的范围内不附带任何明示或默示担保；使用本软件产生的风险由使用者自行承担。

---

## 致谢

感谢 [Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2)、
[PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher)、
[Plain Craft Launcher 2](https://github.com/Hex-Dragon/PCL2) 以及所有上游依赖与开源组件的作者。

以及 Windows 端 **PCL Clock** —— 与 Is Minecraft Launcher 联动使用更佳。
