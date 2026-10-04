# 总体架构

本页从仓库结构、技术选型、两端功能对齐、语言职责、数据持久化，以及与原生辅助进程 / DLC 的关系六个角度，说明 Sylphplay 的整体架构。

仓库同时包含**桌面版**（Electron，仓库根目录）与**手机版**（Flutter，`mobile/`）两套独立实现，二者功能对齐、各自独立构建。

---

## 一、仓库整体结构

```text
.
├── main.js                  # 桌面版主进程：窗口管理、系统集成、IPC、托盘、文件关联、桌面歌词、DLC
├── preload.js               # 预加载脚本：安全暴露 window.sylph API（含平台标识）
├── package.json             # 依赖 / 打包配置（electron-builder，含 win/mac/linux 目标）
├── pnpm-workspace.yaml      # pnpm 配置：允许 electron 执行安装脚本（allowBuilds）
├── CONTRIBUTING.md          # 贡献规范与产品方向约束
├── README.md                # 项目总览
├── LICENSE                  # MIT 协议
├── .github/
│   └── workflows/           # CI：5 个工作流（桌面 3 + 手机 2）
├── app/                     # 桌面版渲染进程（原生 HTML / CSS / JS）
│   ├── index.html           # 主界面（HTML 骨架）
│   ├── styles.css           # 主界面样式
│   ├── renderer.js          # 渲染进程逻辑（媒体 / 队列 / 歌词 / 设置 / 实验特性）
│   ├── lyrics.html          # 桌面歌词悬浮窗
│   ├── align.html           # 强制对齐窗口（Windows）
│   ├── align.js             # 强制对齐窗口逻辑（Windows）
│   └── sylph.svg            # 矢量品牌资源
├── assets/                  # 图标（icon.ico / icon.png）、截图与 Font Awesome 静态资源
├── assoc-helper/            # C# 文件关联工具源（net10，自包含单文件，仅 Windows）
│   ├── assoc-helper.csproj
│   └── Program.cs
├── mobile/                  # 手机版 Flutter 工程
│   ├── lib/                 # Dart 源码（见下）
│   ├── android/             # Android 工程
│   ├── ios/                 # iOS 工程
│   └── assets/              # 图标等静态资源
├── .dlc/                    # 本地 DLC 工作目录（被 .gitignore 忽略，不入库）
│   └── align/               # 「强制对齐」DLC 源码与构建产物（Python + C# Avalonia + 引擎）
└── dist/                    # electron-builder 输出目录（构建生成，勿提交）
```

> 说明：`.dlc/`、`.intro/`（介绍页独立仓库克隆）、`todo.md`、`dist/`、`node_modules/`、`mobile/build/` 等均被 `.gitignore` 排除，不属于入库内容。

### 手机版 `mobile/` 目录

```text
mobile/
├── lib/
│   ├── main.dart            # 入口：初始化后台音频（just_audio_background）与音频会话（audio_session）
│   ├── models/              # 数据模型（media_item.dart、app_settings.dart）
│   ├── state/               # 播放状态（playback.dart）与应用状态（app_state.dart）
│   ├── logic/               # 歌词（lrc.dart）、自动查找（auto_lyrics.dart）、可视化、
│   │                        #   视频缩略图（video_thumb.dart）、媒体探测（media_probe.dart）
│   ├── theme/               # 主题
│   └── ui/                  # 界面（audio / video / image / queue_panel / settings / info）
├── android/                 # Android 工程（Kotlin DSL 构建脚本）
├── ios/                     # iOS 工程（Info.plist 声明 UIBackgroundModes: audio）
└── assets/                  # 图标等静态资源
```

---

## 二、桌面版与手机版技术选型对比

| 维度 | 桌面版 | 手机版 |
| --- | --- | --- |
| 宿主框架 | Electron 33 | Flutter（Dart） |
| 界面技术 | 原生 HTML / CSS / JavaScript（无前端框架） | Flutter Widget（Dart） |
| 进程模型 | 主进程 + 渲染进程 + 预加载脚本（三进程模型） | 单进程 UI 线程 + 后台音频服务 |
| 音频后端 | Web Audio / HTML5 media 元素 | `just_audio`（`just_audio_background` + `audio_session`） |
| 视频后端 | HTML5 `<video>` | `video_player` |
| 状态管理 | 渲染进程内的全局状态对象（`S`） | `ChangeNotifier` + `provider` |
| 持久化 | 渲染层 `localStorage` + 主进程 `userData` 文件 | `shared_preferences` |
| 图标 | Font Awesome Free 6（静态资源） | `font_awesome_flutter` |
| 平台特有能力 | 托盘、设为默认打开方式、强制对齐 DLC（仅 Windows） | 后台播放（锁屏 / 通知栏 / 耳机按键） |
| 打包 | electron-builder（NSIS / dmg / deb） | Flutter 构建（APK / 未签名 IPA） |
| 目标平台 | Windows / macOS / Linux（x64） | Android / iOS |

---

## 三、两端如何做到「功能对齐」

两端在**产品定位与交互思路**上保持一致，而不是共享代码：

1. **同一套产品定位**：音频 / 视频 / 图片三合一、本地优先、无在线曲库、默认不联网。两端 README 均明确此点。
2. **同一套扩展名分类**：桌面版 `main.js` 的 `MEDIA_EXT` 与手机版 `mobile/lib/models/media_item.dart` 的 `MediaExt` 分类表**逐项一致**（图片 12、视频 13、音频 13，共 38 种），因此两端能识别的媒体类型相同。
3. **同一套持久化 key**：手机版 `shared_preferences` 使用与桌面版 `localStorage` **同名**的键（`sylph:settings`、`sylph:queue`、`sylph:qview`、`sylph:qfilter`、`sylph:progress`），数据结构也刻意对齐（如播放模式 `PlayMode` 枚举与桌面版 `MODES` 对应）。
4. **同一套播放语义**：播放模式（无 / 单曲循环 / 列表循环 / 顺序播放 / 随机播放(智能) / 随机播放）、断点续播条件、歌词解析与逐字高亮等，两端的实现注释中均标注「对应桌面版 XXX」。
5. **平台特有能力各自保留**：桌面版的「设为默认打开方式」「强制对齐 DLC」依赖 Windows 专有组件，手机版不提供；手机版的「后台播放 / 音频可视化频谱」等则贴合移动端场景。

> 结论：两端**功能对齐**，通过「统一的产品定义 + 一致的数据模型与命名 + 逐项对齐的实现逻辑」达成，而非代码复用。

---

## 四、各语言职责

| 语言 | 出现位置 | 职责 |
| --- | --- | --- |
| JavaScript | `main.js` | 桌面版主进程：仅处理系统集成——窗口生命周期、单实例锁、托盘、系统打开转发、文件关联 IPC、桌面歌词窗口、DLC 管理、后台节流 |
| JavaScript | `preload.js` | 预加载脚本：通过 `contextBridge` 安全暴露 `window.sylph` API（含平台标识 `platform`），作为渲染进程与主进程的通信桥 |
| JavaScript | `app/renderer.js`、`app/align.js` | 渲染进程业务逻辑：媒体 / 队列 / 歌词 / 设置 / 实验特性；强制对齐窗口逻辑 |
| HTML | `app/*.html` | 界面骨架：主界面、桌面歌词悬浮窗、强制对齐窗口 |
| CSS | `app/styles.css` | 主界面样式与主题 |
| Dart | `mobile/lib/**` | 手机版全部业务与 UI 逻辑 |
| C# / .NET | `assoc-helper/` | 文件关联工具（`net10.0`、`win-x64`、自包含单文件 `assoc-helper.exe`），仅 Windows 调用 |
| C# / .NET | `.dlc/align/csharp/` | 强制对齐 DLC 的 GUI（Avalonia），仅 Windows 的对齐工具 |
| Kotlin | `mobile/android/` | Android 工程构建脚本（Kotlin DSL：`build.gradle.kts`、`settings.gradle.kts`）与 Gradle 配置 |
| Python | `.dlc/align/python/` | 强制对齐底层引擎（基于 `faster-whisper`），打包为 `align_engine.exe` |

> 桌面版约定：**系统集成进 `main.js`，业务逻辑进 `app/`**，两者职责清晰、互不侵入（见 [Contributing](Contributing) 的「图层安全」）。

---

## 五、数据与设置持久化位置对比

### 桌面版

| 数据 | 位置 | 键 / 文件 |
| --- | --- | --- |
| 应用设置 | 渲染层 `localStorage` | `sylph:settings` |
| 播放队列 | 渲染层 `localStorage` | `sylph:queue` |
| 队列视图（列表 / 网格） | 渲染层 `localStorage` | `sylph:qview` |
| 队列类型筛选 | 渲染层 `localStorage` | `sylph:qfilter` |
| 断点续播进度 | 渲染层 `localStorage` | `sylph:progress`（`{路径: 秒}`） |
| 桌面歌词样式 | 主进程 `userData` 目录 | `desktop-lyrics.json` |
| 窗口尺寸 / 位置 | 主进程 `userData` 目录 | `window-state.json` |
| 关闭到托盘开关 | 主进程 `userData` 目录 | `tray-on-close.json` |
| 强制对齐 DLC | 主进程 `userData/dlc/` | 下载的 zip 与解压产物 |

> `userData` 为 Electron 的 `app.getPath('userData')` 目录（随操作系统与用户而定，如 Windows 下通常位于 `%APPDATA%` 对应产品目录）。

### 手机版

| 数据 | 位置 | 键 |
| --- | --- | --- |
| 应用设置 | `shared_preferences` | `sylph:settings` |
| 播放队列 | `shared_preferences` | `sylph:queue` |
| 队列视图 | `shared_preferences` | `sylph:qview` |
| 队列类型筛选 | `shared_preferences` | `sylph:qfilter` |
| 断点续播进度 | `shared_preferences` | `sylph:progress` |

> 手机版为对齐桌面版，**刻意复用了相同的键名与 JSON 结构**；`shared_preferences` 对应桌面版的 `localStorage`。

---

## 六、与原生辅助进程与 DLC 的关系

### assoc-helper（原生辅助进程）

- 独立 C# / .NET 单文件可执行（`assoc-helper.exe`），仅在用户主动点击「设为默认打开方式」时由主进程调用（**仅 Windows**）。
- 在**当前用户级别**注册 38 种媒体格式关联，**无需管理员权限**。
- 通过 `electron-builder` 的 `extraResources` 随 Windows 安装包分发到资源根目录。
- 非 Windows 平台上，相关 IPC（如 `set-default-app`）直接返回「不支持」，入口在渲染层隐藏。

### DLC（强制对齐）

- 用于给普通歌词做**字级强制对齐**，生成可逐字高亮的歌词，**仅 Windows**。
- 主进程在设置中「强制对齐 DLC」开启后，从多镜像自动竞速下载并解压对齐引擎到 `userData/dlc/`；界面逻辑已从 DLC 内的 C# GUI 移植进 `app/align.html` + `app/align.js`，运行时仍调用 DLC 内的 `align_engine.exe`。
- 引擎用法：`align_engine.exe --audio <音频> --lrc <歌词> --out <结果 json> [--language zh]`，结果 JSON 结构为 `{ lines: [{ text, start, words: [{ char, start }] }] }`。
- 非 Windows 平台上 `dlc:status` / `dlc:download` 等 IPC 均返回 `unsupported`，入口不显示。

---

## 相关页面

- [Building](Building)：如何从源码构建两端与原生组件
- [Contributing](Contributing)：代码分层与本项目的职责约定
- [FAQ](FAQ)：联网、平台差异等常见问题

---

[返回首页](Home)