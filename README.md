# Is Minecraft

> 该仓库与 PCL Clock 联动使用更佳。

**Is Minecraft** 是一款面向 Android 设备的 **Minecraft: Java Edition** 启动器：界面按 PCL2（Plain Craft Launcher 2）的版式与交互重新打造，带液态玻璃外观；启动核心沿用成熟的移动端 Java 启动方案，并在此基础上重做了下载、登录、三端互联与游戏内触控。

Windows 端搭配 **PCL Clock** 使用（三端互联、局域网直传文件等）体验更佳。

---

## 功能介绍

### 启动与实例
- 支持新建、复制、删除、重置游戏实例，每个实例独立保存渲染器、内存、Java 参数等版本设置
- 原版游戏与 Fabric / Forge / NeoForge / Quilt / OptiFine 等加载器安装
- 多渲染器可选，对 Sodium / Iris 等要求桌面 GL 3.3+ 的模组做自动兼容
- 崩溃页、启动日志与错误提示可读、可复制

### 下载
- 高速多线程下载引擎：32 条并发连接（可调）、断点续传、失败自动换源重试
- 原版游戏、加载器、Mod / 整合包 / 资源包 / 光影包 / 存档
- 资源来源支持 Modrinth、CurseForge 及镜像源
- 整合包导入导出（本地文件、系统分享接入）
- 下载任务进度集中管理，通知栏常驻显示总体进度与实时速度

### 登录
- 离线账户、微软正版验证（设备码授权，内置浏览器 + 系统浏览器兜底）
- 第三方认证登录
- 多账户与角色切换

### 三端互联
- 手机与电脑（PCL Clock）/ 其他设备在同一个 Wi-Fi 下自动发现，应用内直接收发文件，不经过网页端
- 支持多选文件、发给全部在线设备、手动填写 IP 添加设备
- 接收前询问（可临时「都收下」）、实时进度、传输记录、接收后一键打开
- 接收前校验剩余存储空间，防止超大文件撑爆存储
- 公网中转（FRP）模块已按完整形态预留，待独立验证系统上线后开放

### 游戏内操作
- 保留启动器原有的触控按键方案
- 新增仿 **基岩版** 触控方案：准星保持十字准星，按键布局与手感按基岩版逻辑重做，操作更顺滑
- 支持手柄、键鼠外设与振动反馈

### 界面与个性化
- 启动 / 下载 / 互联 / 设置 / 更多 顶栏分区，左栏列表 + 右侧内容区的 PCL 风格布局
- 主题、背景、自定义主页（PCL 主页 XAML / 网页 / 本地文件）、标题栏 Logo 均可调整
- 移植了 Windows 版 PCL Clock 的加载动画与插画（三只小酒狐 GIF、镐子挥动动画、小酒狐抱文件插画）
- 启动页 / 加载动画 / 弹窗均有流畅过渡
- 插件机制：皮肤插件、界面插件以独立 APK 形式安装

---

## 底层与基于

| 层面 | 说明 |
|---|---|
| 启动核心 | 基于 [Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2)（上游基线 2.8.1）与 [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher) 的启动方案：LWJGL、OpenAL/OpenGL 桥接、Java 运行时管理 |
| 界面 | 使用 **Kotlin + Jetpack Compose** 编写；版式与交互参照 [PCL2](https://github.com/Hex-Dragon/PCL2) 重新实现（未使用其源代码） |
| 运行环境 | Android（minSdk 26 / targetSdk 34 / compileSdk 37），Gradle 9.5，JDK 21，Kotlin 协程 + StateFlow 任务系统 |
| 下载 | 自研分段多线程下载引擎：探测服务器范围请求能力、按连接测速择优、动态分段、镜像换源 |
| 登录 | 微软 OAuth 设备码流程 + 第三方认证接口 + 离线账户，本地安全存储凭据 |
| 互联 | 局域网 UDP 自动发现 + TCP 直传协议；接收端人工确认；FRP 公网中转预留 |
| 架构模式 | 单 Activity + Compose 声明式界面；`PclRuntime` 承载运行时状态，`TaskSystem` 统一管理任务；MMKV 持久化设置；数据与界面分离（`ui/pcl2/data`） |

### 项目架构（模块划分）

| 模块 / 目录 | 职责 |
|---|---|
| `ZalithLauncher/` | 启动器主模块 |
| `…/ui/pcl2/` | PCL2 风格界面：外壳、顶栏、左栏、各版块页面 |
| `…/ui/pcl2/components/` | PCL 控件库：按钮、列表项、卡片、弹窗、下拉、Windows 版动画素材 |
| `…/ui/pcl2/pages/` | 启动 / 下载 / 安装 / 设置 / 更多 / 三端互联等页面 |
| `…/ui/pcl2/data/` | 界面数据层：外观与皮肤设置、主页预设与加载、远程文案等 |
| `…/coroutine/` | 协程任务系统（`Task` / `TaskSystem`，进度、阶段、速度均为 `StateFlow`） |
| `…/game/` | 游戏下载、版本安装、启动、渲染器、账号、插件管理 |
| `…/game/download/` | 分段下载引擎、镜像测速、安装器 |
| `…/keepalive/` | 前台保活服务：后台下载时在通知栏显示总进度与速度 |
| `CardGrid/` `ColorPicker/` `InputMap/` `LayerController/` `LWJGL/` `Terracotta/` | 渲染、输入映射、按键布局、触控层、联机等子模块 |

### 基本信息

| 项 | 值 |
|---|---|
| 名称 | Is Minecraft |
| 平台 | Android（minSdk 26，targetSdk 34） |
| 当前版本 | 1.27.0 |
| 应用包名 | `com.pclclock.launcher` |
| 许可证 | GNU GPLv3 |

---

## 声明

1. **修改版声明**：本项目基于 Zalith Launcher 2 修改而来，**不是** Zalith Launcher 2 的官方版本，与其作者无隶属关系，亦未获其背书。按 GNU GPLv3 分发，上游版权归 MovTery 及贡献者所有。
2. **PCL2 声明**：界面仅参照 Plain Craft Launcher 2 的版式与交互重新实现，未使用其源代码；`Zalith Launcher`、`Plain Craft Launcher`、`PCL2` 等名称与标识归各自权利人所有。
3. **Minecraft 声明**：Minecraft 是 Mojang Studios / Microsoft 的商标。本项目与 Mojang、Microsoft 无关联，未获其背书；安装包不包含任何 Mojang 的游戏资产。
4. **与 PCL Clock 的关系**：PCL Clock 是 Windows 端的独立软件，本项目与其联动使用（如三端互联互传），但二者各自独立维护。
5. **仓库现状**：本仓库目前仅包含本说明文档，源代码与安装包**尚未上传**，后续视情况公开。
6. **无担保**：本软件按「现状」提供，在适用法律允许的范围内不附带任何明示或默示担保。

---

## 致谢

感谢 [Zalith Launcher 2](https://github.com/ZalithLauncher/ZalithLauncher2)、[PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher)、[PCL2](https://github.com/Hex-Dragon/PCL2) 以及所有上游依赖的作者。