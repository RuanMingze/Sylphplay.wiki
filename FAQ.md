# 常见问题（FAQ）

本页汇总关于 Sylphplay 的联网行为、安装包签名、平台差异、功能边界等常见问题，答案均以仓库文档与源码为依据。

---

## 一、联网与隐私

### Sylphplay 会联网吗？

**默认不会。** 默认状态下不发起任何网络请求。

仅有两个**实验特性**会在你**手动开启后**联网，且默认均为关闭，可随时关回：

1. **自动寻找缺失歌词**：本地没有同名 `.lrc` 时，调用公开歌词服务 **LRCLIB**（`lrclib.net`）查询；
2. **强制对齐 DLC**：下载对齐引擎（**仅 Windows**）。

桌面版与手机版均遵循此约定。手机版的联网请求还带有来源声明的 User-Agent（`Sylphplay/1.0 (https://ruanftrix.cn)`），并且不带 Cookie、拒绝重定向、限制响应体积，以降低被篡改的风险。

### 播放本地文件或打开文件夹会联网吗？

不会。选择文件、扫描本地媒体目录、播放本地媒体等均为纯本地行为。

### 支持播放网络 URL 吗？

支持。桌面版支持把浏览器标签页 URL 拖入播放；手机版可添加 URL，并会对不带扩展名的流媒体直链做内容类型（Content-Type）探测。此时访问的是**你自己提供的地址**，属于你主动发起的联网行为。

---

## 二、安装包与签名

### iOS 为什么提供的是未签名 IPA？

因为 iOS 应用签名需要 Apple 开发者账号与证书，而本项目是个人开源项目。CI 使用 `flutter build ios --release --no-codesign` 构建，再手工封装成 `Payload/` 结构并压缩为 `.ipa`。安装该未签名 IPA 需要你自备签名方式（如自行用证书重签、使用自签名工具等）。

### macOS 打开时被 Gatekeeper 拦截怎么办？

macOS 产物**默认未签名**，首次打开会被 Gatekeeper 拦截。正式分发需 Apple 开发者签名与公证；本地自用可在确认来源可信的前提下，通过系统的「仍要打开」方式放行。

### Android APK 用的是什么签名？

仓库的 Android 构建会读取 `mobile/android/key.properties`（该文件不入库）：

- 存在时使用其中的 release 签名；
- **不存在时回退到 debug 签名**。

因此，若构建环境中没有配置密钥，产出的 release APK 实际使用 debug 签名，属于调试用途。

---

## 三、平台差异

### 为什么 Linux 只有 deb 包？

`package.json` 的 `build.linux.target` 只配置了 `deb` 一种目标格式（x64），因此官方只发布 `.deb`。其他发行版用户可自行从源码构建或转换包格式（见 [Building](Building)）。

### 为什么「设为默认打开方式」仅 Windows？

该功能依赖内置的 Windows 专有工具 `assoc-helper.exe`（通过注册表在**当前用户级别**注册 38 种媒体格式关联）。macOS / Linux 缺少对应的注册表机制与 helper，因此入口与 IPC 已在非 Windows 平台自动禁用。

### 为什么「强制对齐 DLC」仅 Windows？

字级强制对齐依赖 Windows 版的对齐引擎（`align_engine.exe`，基于 Python + faster-whisper 打包），macOS / Linux 上不提供该引擎，因此不显示相关入口。

### 手机版为什么没有「设为默认打开方式」和「强制对齐 DLC」？

这两项是桌面版且主要为 Windows 的专有能力，手机版不提供。手机版提供了贴合移动场景的能力，如**后台播放**（锁屏 / 通知栏 / 耳机线控）与**音频可视化频谱**。

### 各平台支持「以 Sylphplay 打开」转发吗？

支持，但实现方式不同：

| 平台 | 实现方式 |
| --- | --- |
| Windows | 注册表关联 + 命令行参数 |
| macOS | Finder 的 `open-file` 事件 |
| Linux | 命令行参数 |

托盘行为也按平台差异化处理：Windows 单击唤回窗口；macOS 使用模板图标随菜单栏明暗反色、关闭到托盘时隐藏 Dock；Linux 统一走托盘菜单。

---

## 四、功能与产品边界

### 为什么没有在线曲库 / 音乐市场？

Sylphplay 是定位明确的本地播放器（音频 + 视频 + 图片），不做音乐市场、在线曲库或付费 / 版权内容。这既出于个人项目的版权与付费现实，也为了避免偏离「不只做音乐」的产品初心。此类请求会被友好地关闭。详见 [Contributing](Contributing)。

### 支持哪些媒体格式？

内置识别 **38 种扩展名**：

- **图片（12）**：jpg、jpeg、png、gif、webp、bmp、avif、jpg2、j2k、jpf、ico、jfif
- **视频（13）**：mp4、webm、mkv、mov、m4v、ogv、avi、mpg、mpeg、3gp、3g2、ts、m2ts
- **音频（13）**：mp3、wav、ogg、oga、opus、m4a、aac、flac、wma、weba、amr、mid、midi

桌面版与手机版使用一致的分类表。

### 歌词支持哪些形式？

- LRC 解析，含 GBK 编码兜底（兼容酷我等下载源）；
- 双语 LRC 与逐字（卡拉 OK）高亮；
- 桌面版提供可拖动、置顶的桌面歌词悬浮窗；
- 支持手动导入歌词、查找同名 `.lrc` sidecar 文件；
- 实验特性「自动寻找缺失歌词」在开启后可联网从 LRCLIB 获取。

### 什么是「强制对齐」？它怎么工作？

它给普通歌词做**字级强制对齐**，生成可逐字高亮的歌词。开启实验特性「强制对齐 DLC」后，应用会下载对齐引擎，之后在顶栏「强制对齐」窗口中选音频与歌词运行对齐。该功能仅 Windows，需要下载引擎（首次使用引擎可能还需下载模型文件，属于你手动开启后的联网行为）。

---

## 五、数据与使用

### 我的设置、队列、播放进度存在哪里？重装会丢吗？

- **桌面版**：设置 / 队列 / 进度 / 视图 / 筛选存于渲染层的 `localStorage`（键：`sylph:settings`、`sylph:queue`、`sylph:qview`、`sylph:qfilter`、`sylph:progress`）；桌面歌词样式、窗口状态、关闭到托盘开关、DLC 等存于 Electron 的 `userData` 目录。
- **手机版**：对应数据存于 `shared_preferences`，使用与桌面版**同名**的键。

这些数据随应用数据目录保存；卸载或清除应用数据会导致丢失。跨设备不会自动同步（本产品无账号与云同步）。

### 关闭窗口后音乐停了，怎么保持后台播放？

桌面版默认「关闭到后台播放」（关闭窗口最小化到托盘，继续播放），该开关以 `tray-on-close.json` 持久化。手机版通过 `just_audio_background` + `audio_session` 支持后台播放，并由锁屏 / 通知栏 / 耳机线控控制。

### 播放音频时偶发短暂中断是怎么回事？

这是 Windows 下独占模式或默认设备切换时，WASAPI 端点抢占可能造成的短暂音频中断。它属于 Chromium 的硬限制，无法在 JavaScript 层修复。

---

## 六、参与与反馈

### 如何反馈问题或提建议？

在 GitHub 仓库提交 Issue（或 Pull Request）：

- 仓库地址：<https://github.com/RuanMingze/Sylphplay>
- 提交前请先检索是否已有相同 Issue / PR，并写清复现步骤或变更动机。

详见 [Contributing](Contributing)。

### 为什么必须用 pnpm？

项目强制使用 **pnpm** 作为包管理器，请勿使用 npm / yarn 提交 lock 文件变更。`pnpm-workspace.yaml` 通过 `allowBuilds` 允许 `electron` 执行安装脚本。

### 在哪里下载安装包？

在 Releases 页面：<https://github.com/RuanMingze/Sylphplay/releases>。当前版本为 **v1.0.0**，产物命名见 [Building](Building)。

---

## 相关页面

- [Home](Home)：项目总览与导航
- [Architecture](Architecture)：整体架构
- [Building](Building)：如何编译
- [Contributing](Contributing)：如何贡献

---

[返回首页](Home)