Sylphplay 桌面版基于 Electron 构建，采用"主进程 + 多渲染窗口 + 预加载桥接"的架构，将音频、视频、图片三类本地媒体统一到一个自定义无边框窗口应用内，并额外提供桌面歌词小窗与内置"强制对齐"工具窗口。

# 桌面版架构

## 1. 技术栈与版本

以下版本号全部来自项目根目录的 `package.json`。

| 项目 | 值 | 说明 |
| --- | --- | --- |
| 应用名 / 产品名 | `sylphplay` / `Sylphplay` | `package.json` 的 `name` / `productName` |
| 版本 | `1.0.2` | `version` |
| 主入口 | `main.js` | `main` 字段 |
| 运行时 | Electron `^33.2.0` | `devDependencies.electron` |
| 打包工具 | electron-builder `^25.1.8` | `devDependencies.electron-builder` |
| 运行时依赖 | `axios ^1.20.0`、`@resvg/resvg-js ^2.6.2`、`sharp ^0.35.5` | `dependencies` |
| 包管理器 | pnpm | 仓库内含 `pnpm-lock.yaml`、`pnpm-workspace.yaml`，脚本使用 `pnpm dist:win` |
| Node 要求 | 未在 `package.json` 声明 `engines` 字段 | 使用 Electron 33 内置的 Node.js 运行时，即 Node `20.18.0`（随 Electron 33.0.0 一同发布，同时内置 Chromium `130.0.6723.44`、V8 `13.0`） |

补充说明：

- 运行脚本：`start`（`electron .`）、`dev`（`electron . --dev`，会打开独立 DevTools）、`dist`/`dist:win`/`dist:mac`/`dist:linux`。
- `dist:win` 会先执行 `build:assoc`，用 `dotnet publish` 把 `assoc-helper/assoc-helper.csproj` 发布为 `win-x64` 单文件，再执行 electron-builder。
- `assoc-helper` 是一个 C#（`net10.0`）控制台程序，通过 `extraResources` 打包进 Windows 版资源目录。
- 打包目标：Windows NSIS（x64）、macOS DMG（x64）、Linux deb（x64）。
- 应用标识：`appId` = `com.ruanftrix.sylphplay`，作者 `Ruanftrix <support@ruanftrix.cn>`，许可证 MIT。

## 2. 进程与窗口模型

Sylphplay 的桌面端由**一个主进程**与**三个渲染进程窗口**构成；`preload.js` 并不是独立进程，而是由 Electron 注入到每个渲染进程中的桥接脚本。

| 角色 | 载体 | 职责 |
| --- | --- | --- |
| 主进程 | `main.js` | 创建窗口、托盘、单实例锁、文件/文件夹对话框、目录扫描、系统集成（默认打开方式）、DLC 下载与对齐引擎调度 |
| 预加载脚本 | `preload.js` | 通过 `contextBridge` 在渲染进程主世界暴露 `window.sylph`，封装 `ipcRenderer.invoke/send/on` |
| 主窗口渲染进程 | `app/index.html` + `app/renderer.js` | 播放器主体：队列、三类媒体渲染、歌词、设置、DLC 控件 |
| 桌面歌词窗口渲染进程 | `app/lyrics.html`（内联脚本） | 置顶透明歌词小窗，自驱动逐字填充动画与拖动 |
| 强制对齐窗口渲染进程 | `app/align.html` + `app/align.js` | 内置强制对齐 GUI（单文件/批量），驱动 DLC 引擎 |

三者的关系：

```
main.js (主进程)
  |-- BrowserWindow #1 (主窗口)  -> app/index.html  + renderer.js   <- preload.js
  |-- BrowserWindow #2 (桌面歌词) -> app/lyrics.html                <- preload.js
  |-- BrowserWindow #3 (强制对齐) -> app/align.html  + align.js     <- preload.js
```

### 2.1 三个 BrowserWindow 的配置差异

| 配置项 | 主窗口（`createWindow`） | 桌面歌词窗口（`ensureLyricsWin`） | 强制对齐窗口（`openAlignWin`） |
| --- | --- | --- | --- |
| 页面 | `app/index.html` | `app/lyrics.html` | `app/align.html` |
| 宽度 | 记忆值，默认 `1280` | 记忆值，默认 `920` | `980` |
| 高度 | 记忆值，默认 `800` | `92`（固定） | `680` |
| x / y | 记忆值（不在任何屏幕上则丢弃） | 主屏工作区底部居中（`y = workArea.bottom - 170`） | 未指定（系统默认） |
| 最小尺寸 | `minWidth 820` / `minHeight 560` | 无（`resizable:false`） | `minWidth 780` / `minHeight 540` |
| `frame` | `false`（自定义标题栏） | `false` | `false` |
| `transparent` | 未设置（不透明） | `true` | 未设置（不透明） |
| `resizable` | 默认 `true` | `false` | 默认 `true` |
| `alwaysOnTop` | 未设置 | `true`，并再调 `setAlwaysOnTop(true,'screen-saver')` | 未设置 |
| `skipTaskbar` | 未设置（`false`） | `true` | 未设置 |
| `focusable` | 未设置（`true`） | 显式 `true`（注释：透明无焦点窗口在部分 Chromium 下点击/悬停会被吞） | 未设置 |
| `hasShadow` | 未设置 | `false` | 未设置 |
| `fullscreenable` | 未设置 | `false` | 未设置 |
| `show` | `false` → `ready-to-show` 时 `show()` | 由 `showInactive()` / `hide()` 控制 | `false` → `ready-to-show` 时 `show()` |
| `backgroundColor` | `#17120c` | 无（透明） | `#17120c`（dark）/ `#fbf4ea`（light） |
| 图标 | `assets/icon.png` | 无 | 无 |
| `preload` | `preload.js` | `preload.js` | `preload.js` |
| `nodeIntegration` | `false` | `false` | `false` |
| `contextIsolation` | `true` | `true` | `true` |
| `webSecurity` | `true` | 未设置（默认 `true`） | 未设置（默认 `true`） |
| `sandbox` | 显式 `false` | 未设置（采用 Electron 默认值） | 未设置（采用 Electron 默认值） |
| `backgroundThrottling` | `false`（禁止后台节流，保证后台播放） | `false` | 未设置（默认 `true`） |
| 附加能力 | `setWindowOpenHandler(() => ({action:'deny'}))`；mac 保留标准菜单，其他平台 `Menu.setApplicationMenu(null)` | `setVisibleOnAllWorkspaces(true,{visibleOnFullScreen:true})` | `did-finish-load` 后推送主题与引擎状态 |

其他行为：

- 主窗口在 `maximize` / `unmaximize` 时向渲染层发送 `win-maximize-change`。
- 桌面歌词窗口注册了 `console-message` 与 `render-process-gone` 监听：把歌词窗口的脚本报错/崩溃转发到主进程终端并回灌到主窗口 DevTools，便于排查。
- 强制对齐窗口关闭时，如果仍有对齐任务在跑，会置 `alignCancelled=true` 并 `kill` 所有子进程。
- 应用的 `--dev` 参数（`electron . --dev`）只影响主窗口：`ready-to-show` 后打开独立 DevTools。

## 3. IPC 通道完整清单

通道名、方向、参数与用途均取自 `main.js` 与 `preload.js`。方向约定：

- `渲染 → 主（invoke）`：`ipcRenderer.invoke` ↔ `ipcMain.handle`，有返回值（Promise）。
- `渲染 → 主（send）`：`ipcRenderer.send` ↔ `ipcMain.on`，单向无返回。
- `主 → 渲染（send）`：`webContents.send` ↔ `ipcRenderer.on`。

### 3.1 文件与目录

| 通道名 | 方向 | 参数 | 返回 | 用途 |
| --- | --- | --- | --- | --- |
| `open-files` | 渲染 → 主（invoke） | 无 | `[{path,name,type}]` | 弹出多选文件对话框，返回已按类型分类的媒体项 |
| `open-folder` | 渲染 → 主（invoke） | 无 | `[{path,name,type}]` | 弹出目录对话框，递归扫描（`scanFolder`）返回媒体项 |
| `get-file-meta` | 渲染 → 主（invoke） | `filePath` | `{dir?,path,name,size,type}` 或 `null` | 取文件元信息；目录返回 `dir:true`，非媒体返回 `null` |
| `list-dir` | 渲染 → 主（invoke） | `dirPath, recursive` | `[{path,name,type}]` | 扫描目录（`recursive !== false` 时递归） |
| `classify-url` | 渲染 → 主（invoke） | `url` | `'image'|'video'|'audio'|null` | 按 URL 路径扩展名归类 |
| `open-files-launch` | 主 → 渲染（send） | `files` | — | 作为默认打开方式启动/第二实例时，把媒体文件推给主窗口入队 |

### 3.2 歌词（本地文件）

| 通道名 | 方向 | 参数 | 返回 | 用途 |
| --- | --- | --- | --- | --- |
| `open-lrc` | 渲染 → 主（invoke） | 无 | `{path,content}` 或 `null` | 选择歌词文件（lrc/txt），智能解码后返回文本 |
| `read-lrc` | 渲染 → 主（invoke） | `p` | `string` 或 `null` | 读取指定歌词文件文本 |
| `find-sidecar-lrc` | 渲染 → 主（invoke） | `p` | `string` 或 `null` | 查找与媒体同 basename 的 `.lrc` / `.txt` 同名歌词 |

### 3.3 桌面歌词窗口

| 通道名 | 方向 | 参数 | 返回 | 用途 |
| --- | --- | --- | --- | --- |
| `lyrics:show` | 渲染 → 主（invoke） | `text`（字符串或 `{fill,mode,text,t,pts}`） | — | 推送当前歌词文本/填充载荷；空串隐藏窗口，非空则创建并 `showInactive()` |
| `lyrics:set` | 主 → 渲染（send） | `t` | — | 把歌词文本/载荷发给歌词窗口渲染 |
| `lyrics:state` | 主 → 渲染（send） | `on`（bool） | — | 桌面歌词开关状态回显（供设置项同步） |
| `lyrics:fill` | 渲染 → 主（send） | `s`（`{p,now}`） | — | 逐字填充进度锚点 |
| `lyrics:fill` | 主 → 渲染（send） | `s`（`{p,now}`） | — | 主进程把填充锚点转发给歌词窗口（同名通道） |
| `lyrics:style` | 主 → 渲染（send） | `s`（`{size,color,width}`） | — | 下发音样式（字号/颜色/宽度）给歌词窗口 |
| `lyrics-ui-close` | 渲染 → 主（send） | 无 | — | 歌词窗口关闭按钮 → `setDesktopLyricsOn(false)` |
| `lyrics-ui-style` | 渲染 → 主（send） | `patch` | — | 歌词窗口改字号/颜色 → 合并保存到 `desktop-lyrics.json` 并回推 |
| `lyrics-ui-width` | 渲染 → 主（send） | `w` | — | 歌词窗口手动调宽（限 160–1800）→ 保存并应用 |
| `lyrics-center` | 渲染 → 主（send） | 无 | — | 歌词窗口水平居中于主屏工作区 |
| `lyrics:pos` | 渲染 → 主（invoke） | 无 | `{x,y}` | 取歌词窗口当前坐标（拖动起点） |
| `lyrics:move` | 渲染 → 主（send） | `x, y` | — | 拖动歌词窗口到坐标 |

### 3.4 播放窗口控制与系统集成

| 通道名 | 方向 | 参数 | 返回 | 用途 |
| --- | --- | --- | --- | --- |
| `window-control` | 渲染 → 主（invoke） | `act`（`minimize` / `maximize` / `close`） | `bool`（操作后是否最大化） | 自定义标题栏窗口按钮；作用于当前聚焦窗口或主窗口 |
| `win-is-maximized` | 渲染 → 主（invoke） | 无 | `bool` | 查询主窗口是否最大化（初始化按钮图标） |
| `win-maximize-change` | 主 → 渲染（send） | `v`（bool） | — | 最大化状态变化通知 |
| `set-always-on-top` | 渲染 → 主（send） | `on` | — | 视频播放时窗口置顶开关 |
| `set-background-throttle` | 渲染 → 主（send） | `allowed`（bool） | — | 后台节流开关（`true`=允许节流） |
| `set-tray-on-close` | 渲染 → 主（invoke） | `on`（bool） | `bool` | 设置"关闭时后台播放（到托盘）"，并持久化到 `tray-on-close.json` |
| `set-default-app` | 渲染 → 主（invoke） | 无 | `{ok,...}` / `{ok:false,unsupported/dev/missing/error}` | 调用 `assoc-helper.exe` 写注册表关联（仅 Windows 打包版） |
| `national-flag` | 渲染 → 主（invoke） | 无 | `bool` | 是否带 `--101` 强制参数（国庆彩蛋的独立通道） |

### 3.5 DLC（强制对齐引擎下载）

| 通道名 | 方向 | 参数 | 返回 | 用途 |
| --- | --- | --- | --- | --- |
| `dlc:status` | 渲染 → 主（invoke） | 无 | `{ok,installed,downloading,unsupported?,error?}` | 查询 DLC 是否就绪/正在下载 |
| `dlc:download` | 渲染 → 主（invoke） | 无 | `{ok,installed}` / `{ok:false,message/cancelled/busy/unsupported}` | 多镜像竞速下载 + 断点续传 + Expand-Archive 解压 |
| `dlc:cancel` | 渲染 → 主（invoke） | 无 | `{ok,...}` | 中断当前下载 |
| `dlc:open` | 渲染 → 主（invoke） | 无 | `{ok}` | 打开内置强制对齐窗口（不再启动 DLC 里的 C# GUI） |
| `dlc:remove` | 渲染 → 主（invoke） | 无 | `{ok,...}` | 删除已解压的 DLC 内容与 zip/part |
| `dlc:progress` | 主 → 渲染（send） | `{phase,pct,message,got?,total?,speed?}` | — | 下载阶段/进度/速度推送（主进程每 800ms 汇总一次） |

### 3.6 强制对齐（内置 GUI）

| 通道名 | 方向 | 参数 | 返回 | 用途 |
| --- | --- | --- | --- | --- |
| `align:status` | 渲染 → 主（invoke） | 无 | `{ok,ready,engine,busy,unsupported?}` | 引擎是否就绪、路径、是否忙 |
| `align:open` | 渲染 → 主（invoke） | `theme` | `{ok}` | 打开对齐窗口（已开则唤到前台） |
| `align:pick` | 渲染 → 主（invoke） | `kind`（`audio`/`lrc`/`folder`）, `recursive` | `{ok,...}` | 系统对话框选文件/文件夹；folder 会返回扫描数量与配对歌词数 |
| `align:run` | 渲染 → 主（invoke） | `opts`（audio/lrc/folder/recursive/parallel/debug/language/format） | `{ok,summary,status,...}` | 组装任务、并行调度引擎、汇总结果 |
| `align:cancel` | 渲染 → 主（invoke） | 无 | `{ok,...}` | 取消对齐并 kill 子进程 |
| `align:save` | 渲染 → 主（invoke） | `mode`（`saveas`/`overwrite`/`folder`） | `{ok,message,...}` | 保存结果：单文件另存 / 批量覆盖 / 批量输出文件夹 |
| `align:theme` | 主 → 渲染（send） | `t`（`dark`/`light`） | — | 对齐窗口主题 |
| `align:engine` | 主 → 渲染（send） | `{ready,engine}` | — | 引擎状态 |
| `align:start` | 主 → 渲染（send） | `{total,batch}` | — | 开始 |
| `align:progress` | 主 → 渲染（send） | `{done,total,status}` | — | 进度 |
| `align:tick` | 主 → 渲染（send） | `{file,line}` | — | 当前文件与最近一行输出 |
| `align:log` | 主 → 渲染（send） | `line` | — | 引擎原始日志（受 400ms 节流） |
| `align:finish` | 主 → 渲染（send） | `{summary,status}` | — | 完成汇总 |

## 4. `preload.js` 暴露的 `window.sylph` API

`preload.js` 通过 `contextBridge.exposeInMainWorld('sylph', {...})` 暴露以下成员。语法为 `名称(参数) -> 返回类型`。

平台与桥接基础：

| 成员 | 类型 | 说明 |
| --- | --- | --- |
| `platform` | `string` | `process.platform`，渲染层据此隐藏 Windows 专属入口 |
| `toFileUrl(p)` | `string` | 本地路径转 `file:///` URL（逐段 `encodeURIComponent`） |
| `openFiles()` | `Promise<[{path,name,type}]>` | 调用 `open-files` |
| `openFolder()` | `Promise<[{path,name,type}]>` | 调用 `open-folder` |
| `getFileMeta(p)` | `Promise<object\|null>` | 调用 `get-file-meta` |
| `listDir(p, recursive)` | `Promise<[{path,name,type}]>` | 调用 `list-dir` |
| `classifyUrl(url)` | `Promise<string\|null>` | 调用 `classify-url` |
| `windowControl(act)` | `Promise<bool>` | 调用 `window-control` |
| `isMaximized()` | `Promise<bool>` | 调用 `win-is-maximized` |
| `onMaximizeChange(cb)` | `void` | 监听 `win-maximize-change` |
| `setAlwaysOnTop(on)` | `void`（send） | 调用 `set-always-on-top` |
| `setBackgroundThrottle(allowed)` | `void`（send） | 调用 `set-background-throttle` |
| `setTrayOnClose(on)` | `Promise<bool>` | 调用 `set-tray-on-close` |
| `setDefaultApp()` | `Promise<object>` | 调用 `set-default-app` |
| `nationalParam()` | `Promise<bool>` | 调用 `national-flag` |
| `onOpenFilesLaunch(cb)` | `void` | 监听 `open-files-launch` |

歌词：

| 成员 | 类型 | 说明 |
| --- | --- | --- |
| `openLrc()` | `Promise<{path,content}\|null>` | 调用 `open-lrc` |
| `readLrc(p)` | `Promise<string\|null>` | 调用 `read-lrc` |
| `findSidecarLrc(p)` | `Promise<string\|null>` | 调用 `find-sidecar-lrc` |
| `lyricsShow(text)` | `Promise` | 调用 `lyrics:show` |
| `onLyricsState(cb)` | `void` | 监听 `lyrics:state` |
| `onLyricsSet(cb)` | `void` | 监听 `lyrics:set` |
| `lyricsFill(s)` | `void`（send） | 调用 `lyrics:fill` |
| `onLyricsFill(cb)` | `void` | 监听 `lyrics:fill` |
| `onLyricsStyle(cb)` | `void` | 监听 `lyrics:style` |
| `lyricsClose()` | `void`（send） | 调用 `lyrics-ui-close` |
| `lyricsStyle(s)` | `void`（send） | 调用 `lyrics-ui-style` |
| `lyricsWidth(w)` | `void`（send） | 调用 `lyrics-ui-width` |
| `lyricsCenter()` | `void`（send） | 调用 `lyrics-center` |
| `lyricsPos()` | `Promise<{x,y}>` | 调用 `lyrics:pos` |
| `lyricsMove(x, y)` | `void`（send） | 调用 `lyrics:move` |

DLC：

| 成员 | 类型 | 说明 |
| --- | --- | --- |
| `dlcStatus()` | `Promise<object>` | 调用 `dlc:status` |
| `dlcDownload()` | `Promise<object>` | 调用 `dlc:download` |
| `dlcOpen()` | `Promise<object>` | 调用 `dlc:open` |
| `dlcRemove()` | `Promise<object>` | 调用 `dlc:remove` |
| `dlcCancel()` | `Promise<object>` | 调用 `dlc:cancel` |
| `onDlcProgress(cb)` | `void` | 监听 `dlc:progress` |

强制对齐：

| 成员 | 类型 | 说明 |
| --- | --- | --- |
| `alignOpen(theme)` | `Promise<object>` | 调用 `align:open` |
| `alignStatus()` | `Promise<object>` | 调用 `align:status` |
| `alignPick(kind, recursive)` | `Promise<object>` | 调用 `align:pick` |
| `alignRun(opts)` | `Promise<object>` | 调用 `align:run` |
| `alignCancel()` | `Promise<object>` | 调用 `align:cancel` |
| `alignSave(mode)` | `Promise<object>` | 调用 `align:save` |
| `onAlignTheme(cb)` / `onAlignEngine(cb)` / `onAlignStart(cb)` / `onAlignProgress(cb)` / `onAlignTick(cb)` / `onAlignLog(cb)` / `onAlignFinish(cb)` | `void` | 分别监听 `align:theme` / `align:engine` / `align:start` / `align:progress` / `align:tick` / `align:log` / `align:finish` |

## 5. 平台差异（`IS_WIN` / `IS_MAC` / `IS_LINUX`）

主进程在启动时计算三个常量：

```js
const IS_WIN   = process.platform === 'win32'
const IS_MAC   = process.platform === 'darwin'
const IS_LINUX = process.platform === 'linux'
```

| 能力/行为 | Windows | macOS | Linux |
| --- | --- | --- | --- |
| 强制对齐 DLC | 可用（`dlc:*`、`align:*` 均开放，引擎为 `align_engine.exe`） | 不可用（相关 IPC 返回 `unsupported`） | 不可用（返回 `unsupported`） |
| 设为默认打开方式 | 可用（`set-default-app` 调用 `assoc-helper.exe`，仅打包版） | 不可用（`unsupported`） | 不可用（`unsupported`） |
| 渲染层是否显示相关入口 | 显示"强制对齐"顶栏按钮与"设为默认打开方式"按钮 | 隐藏 | 隐藏 |
| 启动参数 | 支持 `--101`（国庆彩蛋强制参数通道） | 支持同样参数 | 支持同样参数 |
| 托盘图标尺寸 | `16px` | `16pt` 且 `setTemplateImage(true)`（随菜单栏深浅反色） | `22px`（适配多数 DE） |
| 托盘点击行为 | `click` → `showMainWin()` | `double-click` → `showMainWin()`；设了菜单后单击即弹菜单 | 不绑定 click（AppIndicator 下不可靠），依赖菜单 |
| 任务栏/窗口菜单 | `Menu.setApplicationMenu(null)` | 保留 `appMenu`/`editMenu`/`windowMenu` 标准菜单（否则 Cmd+C/V/A/Q 失效） | `Menu.setApplicationMenu(null)` |
| AppUserModelId | `app.setAppUserModelId('com.ruanftrix.sylphplay')`（任务栏图标正确归组） | — | — |
| Dock 图标 | — | 关闭到菜单栏时 `app.dock.hide()`，唤回时 `app.dock.show()` | — |
| 默认打开方式传参方式 | 命令行 `argv` | `open-file` 事件（就绪前先入 `pendingOpenFiles` 队列） | 命令行 `argv` |
| 文件关联辅助程序 | `assoc-helper.exe`（C#，`net10.0`，单文件发布） | 无 | 无 |

渲染进程侧：`renderer.js` 用 `window.sylph.platform === 'win32'` 计算 `IS_WIN`，用于控制"强制对齐"按钮与"设为默认打开方式"入口的显隐；`app/align.js` 与对齐窗口仅在 Windows 下才会被打开。

## 6. 单实例锁、open-file 与第二实例

- **单实例锁**：`app.requestSingleInstanceLock()`。未拿到锁则 `app.quit()`。
- **第二实例**：已运行的实例在 `second-instance` 事件里，从新实例的 `argv` 里解析出媒体文件（`mediaFromArgv`），先 `showMainWin()` 唤回主窗口，再把文件通过 `open-files-launch` 发给渲染层入队。
- **`open-file`（macOS）**：Finder"打开方式 / 拖到应用图标"通过该事件派发：
  - 先 `e.preventDefault()`；
  - 非媒体文件忽略；
  - 应用未就绪时把条目压入 `pendingOpenFiles` 队列；
  - 就绪后 `showMainWin()` 并 `deliverOpenFiles`（`webContents` 仍在加载则挂到 `did-finish-load` 后补发，避免早期事件丢失）。
- **首启合并**：`whenReady` 时把 `pendingOpenFiles` 与 `mediaFromArgv(process.argv)` 合并，待主窗口 `did-finish-load` 后一次性推送。
- **媒体识别**：`mediaFromArgv` 过滤掉以 `-` 开头的参数，仅保留真实存在且扩展名属于图片/视频/音频的文件。

## 7. 窗口状态持久化与托盘

### 7.1 窗口状态持久化

- 文件：`<userData>/window-state.json`，内容为 `{x,y,width,height,maximized}`。
- 保存时机：主窗口 `close` 事件（在判断是否拦截关闭之前先保存）。
- 恢复时机：`createWindow` 时读取，作为 `BrowserWindow` 的初始尺寸/坐标；`ready-to-show` 后若记录为最大化则 `maximize()`。
- 安全校验：`loadWindowState()` 会用所有显示器的 `workArea` 检查窗口矩形是否与任一屏幕有交集，若完全不可见则丢弃记忆值（防止换显示器后窗口跑到屏幕外）。

### 7.2 托盘与后台播放

- 托盘在主进程 `whenReady` 时创建（`createTray`）：图标取自 `assets/icon.png`，缺失则退化为 1×1 透明 `dataURL`；按平台设置尺寸（见平台差异表）。
- 托盘菜单：`显示主界面`（`showMainWin`）/ 分隔线 / `退出 Sylphplay`（`quitApp`）。提示文案随状态变化（"后台播放中，点击恢复" / "已最小化到托盘，音乐仍在播放"）。
- **关闭行为**（`win.on('close')`）：
  - 先保存窗口状态；
  - 若 `isQuitting` 为真（正在显式退出）则放行；
  - 若 `trayOnClose` 为假 → 置 `isQuitting=true` 并 `app.quit()`（关闭即完全退出）；
  - 否则 `e.preventDefault()` + `win.hide()`，并隐藏 macOS Dock、更新托盘提示。
- `trayOnClose` 的取值来源：`<userData>/tray-on-close.json`（`{on:boolean}`，默认 `true`），由 `set-tray-on-close` 更新；渲染层设置项"关闭时后台播放"负责写入。
- **退出流程**（`quitApp`）：置 `isQuitting=true` → 关闭歌词窗口 → 关闭主窗口 → `app.quit()`。主窗口 `closed` 时也会顺带关闭歌词窗口；`window-all-closed` 仅在 `isQuitting` 时 `app.quit()`，保证"关闭到托盘"时进程不退出。
- **防止休眠**：`whenReady` 里调用 `powerSaveBlocker.start('prevent-app-suspension')`，兜底保证后台持续播放。

## 8. 安全模型

实际配置（来自 `main.js` 与 `preload.js`）：

- 所有窗口 `nodeIntegration: false`、`contextIsolation: true`；主窗口另显式 `webSecurity: true`、`sandbox: false`。
- 渲染进程无法直接访问 Node/Electron API，只能使用 `preload.js` 通过 `contextBridge` 暴露的白名单方法。
- 主窗口通过 `setWindowOpenHandler(() => ({ action: 'deny' }))` 拒绝一切新窗口打开请求。
- 各页面使用 CSP `meta`：
  - `app/index.html`：`default-src 'self' file: data: blob: https:`；`script-src 'self' blob: 'unsafe-inline' 'unsafe-eval'`；`media-src file: blob: https:`；`connect-src 'self' file: data: blob: https:` 等（需支持远程媒体与 LRCLIB 联网歌词）。
  - `app/lyrics.html`：`default-src 'self'`；`script-src 'self' 'unsafe-inline'`；`font-src 'self' data:`。
  - `app/align.html`：`default-src 'self'`；`img-src 'self' data:`；`script-src 'self' 'unsafe-inline'`。
- 所有 Linux/Windows 平台默认菜单被清空（`Menu.setApplicationMenu(null)`），避免暴露额外入口；macOS 保留标准菜单以维持系统快捷键。
- 详细的外部输入清洗策略（自动歌词的 LRCLIB 白名单清洗）见 [桌面版交互逻辑](Desktop-Interaction)。

## 9. 素材文件结构与命名约定

### 9.1 目录结构

```
项目根/
├─ main.js                # Electron 主进程
├─ preload.js             # contextBridge 桥接
├─ package.json           # 依赖、electron-builder 配置
├─ pnpm-lock.yaml / pnpm-workspace.yaml
├─ app/                   # 渲染层（打包进 asar）
│  ├─ index.html          # 主窗口页面
│  ├─ renderer.js         # 主窗口渲染逻辑
│  ├─ styles.css          # 主题变量与全部样式
│  ├─ lyrics.html         # 桌面歌词窗口（内联 JS）
│  ├─ align.html          # 强制对齐窗口页面
│  ├─ align.js            # 强制对齐窗口逻辑
│  └─ sylph.svg           # 矢量标识
├─ assets/                # 打包资源目录（buildResources）
│  ├─ icon.png            # 应用/窗口/托盘图标（png）
│  ├─ icon.ico            # Windows 安装包与可执行文件图标
│  ├─ screenshot-home.png # 首页截图
│  └─ fontawesome/        # 本地 Font Awesome（css/all.min.css + webfonts/*）
├─ assoc-helper/          # Windows 文件关联助手（C# / net10.0）
│  ├─ assoc-helper.csproj
│  ├─ Program.cs
│  └─ out/assoc-helper.exe
├─ mobile/                # Flutter 移动端源码（本页不涉及）
└─ dist/                  # electron-builder 输出
```

### 9.2 打包与命名约定

- `build.files`：仅打包 `main.js`、`preload.js`、`app/**/*`、`assets/**/*`。
- Windows 额外资源：`assoc-helper/out/assoc-helper.exe` → 资源的根目录（`process.resourcesPath`）。
- 产物命名（`artifactName`）：
  - Windows：`${productName}-${version}-Windows-${arch}-Setup.${ext}`
  - macOS：`${productName}-${version}-macOS-${arch}-Setup.${ext}`
  - Linux：`${productName}-${version}-Linux-x64-Setup.${ext}`
- 图标：Windows 用 `assets/icon.ico`（安装器/卸载器/头部图标同源），macOS/Linux 用 `assets/icon.png`。
- 应用分类：mac `public.app-category.video`，Linux `AudioVideo`。

### 9.3 用户数据目录（`app.getPath('userData')`）内的文件

| 文件/目录 | 内容 | 写入方 |
| --- | --- | --- |
| `window-state.json` | 窗口位置/尺寸/最大化状态 | 主进程 |
| `desktop-lyrics.json` | 桌面歌词样式 `{size,color,width}`（默认 `{30,'#ffffff',920}`） | 主进程 |
| `tray-on-close.json` | `{on:boolean}` 是否关闭到托盘 | 主进程 |
| `dlc/align-dlc.zip` | DLC 下载的 zip（解压后删除） | 主进程 |
| `dlc/align-dlc.zip.part` | 断点续传临时文件 | 主进程 |
| `dlc/SylphplayAlignDLC/` | DLC 解压产物（引擎 `align_engine.exe` 所在） | 主进程 |
| `dlc/.dlc_work/` | 对齐引擎的工作/模型缓存目录 | 主进程 |

### 9.4 代码命名约定

- JavaScript 使用 `camelCase` 变量/函数、`UPPER_SNAKE_CASE` 常量（如 `MEDIA_EXT`、`DLC_MIRRORS`、`SETTING_DEFS`）。
- CSS 使用 `kebab-case` 类名（如 `.icon-btn`、`.lyrics-line`、`.q-grid-item`）。
- IPC 通道采用命名空间前缀：`lyrics:`（桌面歌词数据）、`lyrics-ui-`（歌词窗口 UI 操作）、`dlc:`、`align:`、`win-`。
- 媒体扩展名分类集中在 `MEDIA_EXT`（`image` / `video` / `audio`），三处共用（主进程分类、对话框筛选、URL 归类）。

## 10. 相关页面

- 交互细节、快捷键、歌词系统与设置项清单：见 [桌面版交互逻辑](Desktop-Interaction)
- 项目总览与移动端说明：见 [首页](Home)

[返回首页](Home)