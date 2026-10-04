# Sylphplay Wiki

Sylphplay 是一款跨平台的**本地多媒体播放器**：把**音频、视频、图片**三类媒体合为一体，坚持**本地优先、默认不联网、无广告、无在线曲库**。

本 Wiki 汇总 Sylphplay 的架构、安装与构建、贡献方式与常见问题，面向使用者、贡献者与自建构建的用户。

---

## 项目定位

Sylphplay **不是**一个音乐播放器，而是一个同时面向音频、视频、图片的本地播放器：

- 音频 / 视频：完整的播放控制（倍速、画质调节、全屏、进度条悬停预览）。
- 图片：支持鹰眼图（Eagle Eye）缩略预览与视窗跟随拖动。
- 歌词：支持 LRC / 卡拉 OK 逐词歌词，桌面版提供歌词悬浮窗。

它是一款强调本地、坚守初心的个人项目：**没有**在线曲库、音乐市场或任何付费 / 版权依赖，也不打算与「云音乐」类产品竞争。详见 [Contributing](Contributing)。

> 关于联网：默认状态下不发起任何网络请求。仅两个实验特性会在你**手动开启后**联网——「自动寻找缺失歌词」（LRCLIB 歌词查询）与「强制对齐 DLC」（下载对齐引擎，仅 Windows）。两者默认关闭，可随时关回。

---

## 核心特性

### 桌面版（Electron）

- 多格式媒体播放：音频 / 视频 / 图片一体体验，内置识别 **38 种扩展名**（图片 12、视频 13、音频 13）。
- 本地优先：支持拖拽文件、文件夹、浏览器标签页 URL 进入播放。
- 播放队列：可持久化（重启保留）、支持拖拽排序、切换当前播放项不打断队列。
- 桌面歌词：可随窗口拖动、独立置顶小窗，支持双语 LRC 与逐字填充。
- 全屏模式：仅显示媒体内容，鼠标移动至边缘才浮现工具栏，超时自动隐藏。
- 图片鹰眼图：缩略图 + 视窗框拖动定位。
- 深浅主题切换。
- 常驻托盘：关闭窗口后后台继续播放，支持单实例转发「以 Sylphplay 打开」。
- 设为默认打开方式：通过内置 .NET helper 一键关联 38 种媒体格式（免管理员权限，**仅 Windows**）。
- 实验特性（设置中开启）：倍速滑块、歌词逐字渐变填充、自动寻找缺失歌词（LRCLIB）、强制对齐 DLC（**仅 Windows**）。

### 手机版（Flutter）

- 音频 / 视频 / 图片本地播放，支持选择文件与文件夹并扫描本地媒体目录。
- 播放队列：可持久化，支持列表 / 网格视图。
- 歌词：LRC 解析（含 GBK 编码兜底，兼容酷我等下载源）、逐字高亮、联网自动查找（LRCLIB）。
- 音频可视化频谱。
- 后台播放：锁屏 / 通知栏 / 耳机线控按键控制。
- 深浅主题、播放倍速与实验特性设置。
- 视频缩略图预览、文件信息查看。

---

## Wiki 导航

| 页面 | 内容简介 |
| --- | --- |
| [Architecture](Architecture) | 项目整体结构、两端技术选型对比、语言职责、持久化位置 |
| [Desktop](Desktop) | 桌面版（Electron）使用与功能说明 |
| [Desktop-Interaction](Desktop-Interaction) | 桌面版交互设计说明 |
| [Mobile](Mobile) | 手机版（Flutter）使用与功能说明 |
| [Mobile-Interaction](Mobile-Interaction) | 手机版交互设计说明 |
| [Building](Building) | 从源码编译两端、原生助手与 CI 说明 |
| [Contributing](Contributing) | 贡献流程、代码规范与产品方向约束 |
| [FAQ](FAQ) | 联网、签名、平台差异等常见问题 |

---

## 快速链接

- GitHub 仓库：<https://github.com/RuanMingze/Sylphplay>
- Releases（下载安装包）：<https://github.com/RuanMingze/Sylphplay/releases>
- 项目介绍页：<https://sylphplay.ruanftrix.cn>

---

## 支持的平台与版本

| 端 | 技术栈 | 支持平台 | 代码位置 |
| --- | --- | --- | --- |
| 桌面版 | Electron 33 + 原生前端 | Windows / macOS / Linux（x64） | 仓库根目录 |
| 手机版 | Flutter（Dart） | Android / iOS | `mobile/` |

**当前版本：v1.0.0**（`package.json` 与 `mobile/pubspec.yaml` 均为 `1.0.0`）。

### v1.0.0 发布产物

| 平台 | 产物文件名 |
| --- | --- |
| Windows | `Sylphplay-1.0.0-Windows-x64-Setup.exe` |
| macOS | `Sylphplay-1.0.0-macOS-x64-Setup.dmg` |
| Linux | `Sylphplay-1.0.0-Linux-x64-Setup.deb` |
| Android | `Sylphplay-1.0.0-Android.apk` |
| iOS | `Sylphplay-1.0.0-iOS.ipa`（未签名） |

> 各平台产物由 GitHub Actions 在打 `v*` 标签时自动构建并作为 artifact 上传；Release 页面的安装包由维护者手动发布。详见 [Building](Building)。

---

## 开源协议

本项目基于 [MIT](https://github.com/RuanMingze/Sylphplay/blob/main/LICENSE) 协议开源。

> 媒体内容版权归各自版权方所有，Sylphplay 仅提供本地播放能力，不包含任何受版权保护的内容或在线资源。

---

[返回首页](Home)