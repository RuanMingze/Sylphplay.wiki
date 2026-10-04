本页描述 Sylphplay 桌面版渲染进程（`app/renderer.js`、`app/lyrics.html`、`app/align.js`）的交互逻辑，包括全局状态、三条媒体导入路径、播放与队列机制、图片/视频/音频三条渲染路径、歌词系统、键鼠交互与设置项清单；所有结论均来自实际代码。

# 桌面版交互逻辑

## 1. 渲染进程全局状态

### 1.1 `S` 状态对象

`app/renderer.js` 用一个全局对象 `S` 保存主窗口运行期状态：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `queue` | `Array<{path,name,type,size,url?}>` | 播放队列 |
| `current` | `number` | 当前项索引，`-1` 表示无 |
| `playing` | `boolean` | 是否正在播放 |
| `settings` | `object` | 用户设置（见 1.2） |
| `imgZoom` | `number` | 图片缩放倍率（0.05–8） |
| `imgRot` | `number` | 图片旋转角度（0/90/180/270） |
| `imgFitActive` | `boolean` | 图片是否处于"适应窗口"状态 |
| `audioCtx` | `AudioContext\|null` | WebAudio 上下文（频谱） |
| `analyser` | `AnalyserNode\|null` | 频谱分析节点 |
| `vizRAF` | `number\|null` | 频谱绘制 rAF 句柄 |
| `volumeFill` | `string` | 音量填充量（备用） |
| `curPath` | `string\|null` | 当前播放项路径（断点续播用） |
| `queueView` | `'list'\|'grid'` | 队列视图模式 |
| `qSearch` / `qFilter` | `string` | 队列搜索词 / 类型筛选（运行期附加，`qFilter` 持久化） |

此外还有若干模块级状态：`shuffleBag`（智能随机洗牌袋）、`switchFades` / `pausing`（渐变切换与淡出暂停）、`isSeeking`（拖动进度中）、`_muted`（静音）、`pan` / `imgMapDragging` / `vDrag`（拖动手势）、`progressTimer`（进度节流保存）等。

### 1.2 设置对象 `DEFAULT_SETTINGS`

设置默认值（`renderer.js` 顶部）：

```js
theme: 'system',        // system | dark | light
defaultVolume: 80,
defaultSpeed: 1,
playMode: 'all',        // off | one | all | sequence | shuffle_smart | shuffle
autoNext: true,
imgFit: 'contain',      // contain | width | actual | fill
imgMap: false,
vizEnabled: true,
recursiveFolder: true,
showHints: true,
seekStep: 5,            // ←→ 短步进（秒）
seekStepLong: 60,       // ↑↓ 长步进（秒）
picBrightness: 100, picContrast: 100, picSaturation: 100,
vidFit: 'contain',      // contain | cover | fill
videoTopmost: false,
rememberProgress: true,
lyricsLines: 7,
lyricsEnabled: true,
desktopLyrics: false,
trayOnClose: true,
bgAlways: false,
accentColor: '',
// 实验性
expSpeedSlider: false, speedMin: 0.25, speedMax: 4,
expLyricsFill: false, expAutoLyrics: false,
natQuiet: false, _natActive: false
```

注：`applyImgFit()` 仅对 `contain`、`actual`、`fill` 三个取值做处理；设置面板也只暴露这三个。`DEFAULT_SETTINGS` 的注释里虽然列出了 `width`，但该取值既未被 UI 使用、`applyImgFit()` 也未实现对应分支，属注释中遗留的未实现取值。

旧版本设置的迁移：`loadSettings()` 会把旧的 `loopMode` + `shuffle` 组合迁移到新的 `playMode`。

### 1.3 localStorage 持久化键

| 键名 | 内容 | 读写位置 |
| --- | --- | --- |
| `sylph:settings` | 整个 `S.settings` 的 JSON | `saveSettings` / `loadSettings` |
| `sylph:progress` | `{ [path]: seconds }` 断点进度，最多保留约 400 条 | `saveProgress` / `getSavedProgress` |
| `sylph:queue` | 队列条目数组（仅 `path/name/type/size/url(boolean)`） | `saveQueue` / `restoreQueue` |
| `sylph:qview` | `'list'` 或 `'grid'`（队列视图） | `Ctrl.init` 读写 |
| `sylph:qfilter` | `'all' | 'image' | 'audio' | 'video'`（队列类型筛选） | `Ctrl.init` 读写 |

另有主进程侧文件：`window-state.json`、`desktop-lyrics.json`、`tray-on-close.json`（见 [桌面版架构](Desktop)）。

## 2. 媒体导入路径

队列条目结构为 `{ path, name, type, size, url? }`；`type` 由主进程 `classify()` 判定为 `image` / `video` / `audio`，`url:true` 表示远程 URL（播放时直接用 `path` 作为 src，本地文件则经 `window.sylph.toFileUrl()` 转换）。

### 2.1 打开文件

- 入口：顶栏「+」菜单的"选择文件"、空状态"选择文件"按钮、快捷键 `Ctrl/Cmd+O`。
- 调用：`window.sylph.openFiles()` → 主进程 `open-files` → 多选文件对话框 → 返回 `[{path,name,type}]`。
- 入队：`addToQueue(items)`。

### 2.2 打开文件夹

- 入口：顶栏「+」菜单的"添加文件夹"、空状态"添加文件夹"、快捷键 `Ctrl/Cmd+Shift+O`。
- 调用：`window.sylph.openFolder()` → 主进程 `open-folder` → 目录对话框 → `scanFolder()` 递归扫描（**该调用未传 `recursive` 参数，因此始终递归**）。
- 入队：`addToQueue(items)`。
- 另有拖入文件夹路径时走 `listDir(dir, S.settings.recursiveFolder)`，此路径受"递归扫描文件夹"设置控制。

### 2.3 添加 URL

- 入口：顶栏「+」菜单的"添加 URL"。
- 交互：`promptAddUrl()` 动态创建一个 `url-mask` 输入弹窗；回车或"添加到队列"提交，Esc 或点击遮罩取消。
- 分类：`window.sylph.classifyUrl(url)` → 主进程按 URL pathname 扩展名归类；不支持则 toast `不支持该 URL 的媒体格式`。
- 命名：取 URL pathname 最后一段并 `decodeURIComponent` 作为显示名。
- 入队：`addToQueue([{ path:u, name, type, size:0, url:true }])`。

### 2.4 拖放导入

见第 8 节"拖拽与悬停"。拖入本地文件/文件夹时调用 `importPaths`：文件经 `getFileMeta` 校验（非媒体/二进制不计入），目录经 `listDir` 扫描；非媒体文件会 toast 提示数量。

### 2.5 由系统"打开方式"/第二实例导入

主进程通过 `open-files-launch` 推送文件，渲染层在 `Ctrl.init` 中注册 `window.sylph.onOpenFilesLaunch(files => addToQueue(files))`。

## 3. 播放队列

### 3.1 数据结构与持久化

- 条目：`{ path, name, type, size, url? }`。
- `addToQueue` 会按 `path` 去重（已在队列中的不重复添加）；全部重复时 toast `所选内容已在队列中`；有新增则立即 `loadMedia(added[0])` 播放/显示首个新增项。
- `renderQueue` 每次渲染前先 `saveQueue()`，把队列写入 localStorage。启动时 `restoreQueue()` 恢复，完成前用 `queueRestored` 标志禁止写盘（避免启动早期的一次渲染把已有队列当成空清掉）。
- 去重、删除、拖拽排序、清空都会触发 `renderQueue` → 持久化。

### 3.2 过滤与视图

- `filteredQueue()` 依据 `S.qFilter`（类型）与 `S.qSearch`（文件名，忽略大小写）筛选，并保留每条的**真实索引** `qi`，即筛选状态下点击/删除/排序仍作用于真实队列项。
- 列表视图：`.q-item`，含类型图标、名称、类型·大小、删除按钮。
- 网格视图：`.q-grid-item`，含缩略图（图片用源图；视频异步抽帧，抽帧点取视频前 25% 处避开开头黑屏；音频用图标）、删除按钮、当前项标记。
- 缩略图缓存于 `_thumbCache`（`path -> dataURL | 'loading' | null`）；远程 URL 视频因跨域污染 canvas 放弃抽帧。

### 3.3 删除与排序

- 删除：`removeFromQueue(i)`。若删完则 `stopAll + showEmpty`；若删的是当前项则加载 `min(i, len-1)`；若删的在当前项之前则 `S.current--`。
- 排序：HTML5 拖拽（`setupDrag`）。拖拽时通过 `dataTransfer.setData('application/x-sylph-queue', idx)` 标记内部拖动，避免触发全局导入遮罩；drop 时按 `qindex` 移动，并同步修正 `S.current`。

## 4. 播放模式与切换逻辑

### 4.1 六种模式

| 值 | 名称 | 图标 |
| --- | --- | --- |
| `off` | 无 | `fa-ban` |
| `one` | 单曲循环 | `fa-repeat-1` |
| `all` | 列表循环 | `fa-arrows-rotate` |
| `sequence` | 顺序播放 | `fa-arrow-right-long` |
| `shuffle_smart` | 随机播放(智能) | `fa-wand-sparkles` |
| `shuffle` | 随机播放 | `fa-shuffle` |

### 4.2 切换触发

- 控制条"播放模式"按钮打开下拉（`toggleModeMenu`），点选任意项 `setPlayMode`；`window` 点击全局关闭菜单。
- 设置面板"播放模式"下拉同样可切换。
- 切到 `shuffle_smart` 时 `resetShuffleBag()` 重新洗牌；`shuffle`/`shuffle_smart` 时模式按钮加 `state-on` 高亮。
- 播放模式在"上一首/下一首"按钮、媒体 `ended` 事件、键盘 `n`/`p` 中生效。

### 4.3 `next()` 逻辑

```
next():
  if 队列为空 return
  mode = shuffle_smart -> nextSmart()
  mode = shuffle       -> 纯随机：随机选一个不等于当前项的索引
  其它 (off/one/all/sequence):
     若 current < 末位 -> 播放 current+1
     否则若 mode = all  -> 回到 0（列表循环）
     否则 (off/sequence/one 到末尾) -> toast '队列已播放完毕' 并暂停
```

### 4.4 `nextSmart()`（智能随机）

- 维护"洗牌袋"`shuffleBag = { items, pos }`：构建时排除当前项，做 Fisher-Yates 洗牌；一整袋播完才重洗，避免短时间重复。
- 单曲列表（排除当前项后为空）时无法随机，直接返回。

### 4.5 `prev()` 逻辑

- 若当前已播放超过 3 秒，则回到本曲开头（`currentTime = 0`）。
- 否则切到上一索引；若已是第一项则回绕到队尾。

### 4.6 媒体 `ended` 事件

```
ended():
  mode = one -> 重新从 0 播放（单曲循环）
  mode = off -> currentTime=0，停止（不自动下一首）
  其它 -> 若 autoNext 为真则 next()；否则 currentTime=0 并停止
```

## 5. 播放控制

### 5.1 播放 / 暂停与渐变

- `togglePlay()`：若 `switchFades.active`（正在渐变切换）则忽略。
- 播放入口会把音量先置 0，`play()` 成功后用 `fadeVol(m, target, FX.inMs)` 淡入（`FX.inMs = 300ms`）。
- 暂停采用淡出：`fadeVol(m, 0, FX.outMs, () => m.pause())`（`FX.outMs = 360ms`）；淡出过程中再次按下变为立即继续播放。
- 切换媒体（`loadMedia`）时若当前正在播放且音量 > 0.02，先淡出当前项再加载新项；快速连点时合并为"跳到最后一次目标"。音量 ≤ 0.02 或已暂停则直接 `loadMediaNow`。
- `stopCurrent()` 会暂停并移除两个媒体元素的 `src`、重置进度条与时间、停止频谱。

### 5.2 进度

- 进度条 `#seek`：`input` 事件进入"拖动中"（`isSeeking`）并实时更新显示；`change` 事件把 `currentTime` 设置为滑块值。
- `timeupdate` 在非拖动时更新滑块、当前时间、`--fill` 填充色；`durationchange` / `loadedmetadata` 更新总时长。
- 断点续播：`timeupdate` 中以 1500ms 节流 `saveProgress(curPath, currentTime)`；`loadedmetadata` 时若 `rememberProgress` 开启且 `duration > 3`，从记忆位置恢复（要求 `2 < p < duration-1`）。

### 5.3 音量

- 音量滑块 `input` → `setVolume(v, true)`：写入 `defaultVolume`、设置当前媒体音量、更新填充与持久化。
- 默认音量仅在**新播放项开始时**作为目标值使用（`playMedia` 取 `defaultVolume/100`）。
- 静音：`toggleMute()` 在 0 与 `defaultVolume/100` 间切换，并 toast 提示。

### 5.4 倍速

- 控制条 `#speed` 下拉（0.5×–2×）：`change` 时写入 `defaultSpeed`、持久化并 `applyAllRates()`。
- `applyAllRates()` 同时作用于视频元素与音频元素。
- 实验开关 `expSpeedSlider` 会把下拉替换为连续滑块（`replaceSpeedControl`），范围由 `speedMin` / `speedMax` 控制，步进 0.05；关闭开关时移除滑块恢复下拉。

## 6. 三条渲染路径

进入 `loadMediaNow(idx)` 时按 `type` 切换视图（`.show`）并配置控制条：图片显示图片控件、隐藏传输控件与右侧控件；视频/音频显示传输控件；只有音频显示"导入歌词"按钮。

### 6.1 图片

- 视图：`#view-image` / `#image-stage` / `#image-el` + 鹰眼图容器。
- 缩放：`zoomTo(z)` 限幅 0.05–8（保留两位小数），按钮 / 快捷键 / Ctrl+滚轮调用的 `zoomToSmooth` 每步 ±0.15。
- 适应窗口：`fitToContain()` 复位缩放为 1、旋转保留。
- 旋转：`rotateImg()` 每次 +90°（对 360 取模），并 toast 当前角度。
- 平移：在 `#image-stage` 上按下左键拖动，改变图片的 `left` / `top` 百分比；同时 `updateImgMap()`。
- 变换实现：图片以 `position:absolute; left/top:50%` 为锚点，用 `translate(-50%,-50%) rotate(...) scale(...)` 组合；适应状态且未放大时只做居中与旋转。
- **鹰眼图 Eagle Eye**（`S.settings.imgMap` 开启时显示于右下角）：
  - `#img-map` 是 canvas（200×120），绘制整图缩略；
  - `#img-map-win` 是独立 DOM 视野框，按当前缩放与平移计算视野矩形；
  - 在视野框上按下拖动（`setImgViewportFromMap`）移动主图视野，实时换算归一化视口中心并钳制在图内；`wheel`/`mousemove`/`mouseup` 在 window 上监听；
  - 窗口 resize 时重绘鹰眼图。
- 图片信息：`#img-info` / 快捷键打开文件信息面板，显示名称、类型、路径、大小、分辨率。

### 6.2 视频

- 视图：`#view-video` / `#video-el` + 左下角"已暂停"角标 `#vid-pause-badge`。
- 适应方式：`vidFit` → CSS `object-fit`（`contain` 留边 / `cover` 铺满裁剪 / `fill` 拉伸失真）。
- 画面调节：`picBrightness` / `picContrast` / `picSaturation` → 视频元素 CSS `filter`。
- 点击视频切换播放/暂停（仅视频类型），双击全屏。
- 拖动：在视频上按下后水平拖动，按位移比例 × 时长定位 `currentTime`（拖动快进/退）。
- 全屏：`toggleFullscreen()`（`#btn-fs` / `f` / `F` / 视频双击 / `F11`）。全屏时 `FsAutoHide` 生效：
  - 鼠标靠近顶部/底部 24px 显示对应栏；鼠标停在栏上时不因移动而隐藏；鼠标在中间停留 2500ms 后隐藏顶/底栏。
  - 全屏状态切换会替换全屏按钮图标（expand ↔ compress）。
- 进度条悬停缩略图（`initSeekPreview`）：视频类型时，鼠标在进度条上移动会显示 `#seek-pv`（canvas 176×99 + 时间文字），用独立的隐藏 video 抽帧（`seeked`/`loadeddata` 时绘制，`currentTime` 与目标差异 > 0.4s 才 seek）。
- 视频置顶：`videoTopmost` 设置开启时通过 `set-always-on-top` 让窗口置顶。

### 6.3 音频

- 视图：`#view-audio`，包含封面 `#audio-art`（PNG 占位图）、频谱 `#viz`（canvas 800×160）、标题 `#audio-title`、元信息 `#audio-meta`、歌词区 `#lyrics`。
- 频谱（WebAudio）：`startViz()` 用 `createMediaElementSource` + `AnalyserNode`（`fftSize=128`）取 `getByteFrequencyData`，绘制 64 根圆角柱，颜色取 `--accent` / `--accent-2` 渐变；`vizEnabled` 关闭或有歌词时停止（`stopViz` → `drawEmptyViz`）。
- 歌词区：有歌词时隐藏封面与频谱，显示歌词滚动区（见第 7 节）。
- 音频时长在 `loadedmetadata` 时写入 `#audio-meta`。
- 手动导入歌词："导入歌词"按钮（仅音频可见）或 `importLyrics()`。

## 7. 歌词系统

### 7.1 LRC 解析（`Lyrics.parse`）

- 逐行匹配 `[mm:ss.xx]` / `[mm:ss:xx]`（分钟 1–3 位、秒 1–2 位、小数 1–3 位）。
- 每行内多个内联时间戳：
  - 非空文本段 ≥ 2 → 视为**卡拉OK行**，整行只产出一行干净拼接文本，并附 `words = [{t,text}]` 供逐词高亮；
  - 非空文本段 = 1 → 视为**普通行**，文本前的每个时间戳各产出一行（重复副歌场景），文本后的结束时间戳被忽略；
  - 全是空段（纯时间戳行）→ 忽略。
- 解析结果按 `t` 升序排序，存入 `Lyrics.lines`。

### 7.2 歌词加载

- `autoLoadLyrics(item)`（仅 `audio` 类型）：
  1. 会话缓存 `autoLyricCache` 命中 → 直接应用；
  2. 调用 `findSidecarLrc` 查找同名 `.lrc` / `.txt` → 有则应用；
  3. 本地缺失且开启 `expAutoLyrics` 时联网兜底（LRCLIB，见 7.6）。
- 歌词主开关 `lyricsEnabled` 由 `applyLyricsVisibility()` 生效：开→重新加载当前音频歌词；关→清空歌词回到频谱，并连坐关闭桌面歌词。
- 手动导入：`open-lrc` 返回 `{path,content}` → `Lyrics.set(content)`，toast `已导入歌词`。

### 7.3 高亮与分组

- `Lyrics.set()` 后：隐藏封面与频谱、显示歌词区、按 `lyricsLines` 设置高度（每行约 37px，限 3–12 行）。
- 双语/卡拉OK 配对：起始时间相近（±40ms）的相邻行归为一组（`_g`），只高亮组内首行，其余作为次级"副歌词"淡色显示。
- `update(time)` 每 250ms（`setInterval`）计算当前行索引，切换 `.active` / `.sub`，并将当前行 `scrollIntoView({block:'center', behavior:'smooth'})` 居中。

### 7.4 逐字/逐词填充（实验开关 `expLyricsFill`）

- 每行渲染为"底字 + 同尺寸高亮覆盖层（`.lyrl-fill`）"，用 `clip-path: inset(0 X% 0 0)` 从左向右揭示。
- 填充进度 `lineFraction(line, nxt, time)`：
  - **卡拉OK行**：按每词真实时间戳分段，词与词之间线性推进；最后一个字的终点优先取下一句实测起点，只有无下一句时才用"按字数估算"的剩余时长；
  - **普通行**：在 `[行起点, 行起点+估算时长]` 内线性推进，已唱到下一句则强制填满；
  - 每字演唱估算秒数 `LYRIC_PER_CHAR = 0.5`。
- 驱动：主窗口用 rAF 平滑更新本窗口 clip；同时用 `setInterval(100ms)` 调用 `pushFillIpc()` 推送桌面歌词锚点（不依赖 rAF，主窗口最小化/隐藏后仍可靠）。
- 关闭开关时 `Lyrics.applyFill()` 重渲染并停止填充。

### 7.5 桌面歌词小窗同步（数据载荷与调用链）

- 开启条件：`desktopLyrics` 且 `lyricsEnabled`（关闭歌词主开关会强制关闭桌面歌词）。
- **整行推送**（`pushDesktopLyric`）：
  - 关闭或无文本时调用 `window.sylph.lyricsShow('')` 隐藏窗口；
  - 普通模式 payload 为字符串文本；
  - 逐字填充模式 payload 为对象 `{ fill:true, mode:'line', text, t, pts }`，其中 `pts` 是 `lineBreakpoints(line, nxt)` 生成的"分段折线模型" `[[音频秒, 填充分数], ...]`；
  - 用 `key`（含行起始时间）去重，同一句只推一次。
- **逐字进度推送**（`desktopFillPush`）：`window.sylph.lyricsFill({ p, now })`（`p` 为填充分数，`now` 为音频秒），信号以 `p` + `now` 联合去重。
- **调用链**：

```
渲染层(window.sylph)                 主进程(main.js)                     歌词窗口
pushDesktopLyric(obj/text)
  └─ lyricsShow(...)  --invoke-->  ipcMain 'lyrics:show'
                                     ├─ 记录 lastLyricsText
                                     └─ ensureLyricsWin() 后 send 'lyrics:set' --> onLyricsSet(render)
desktopFillPush(p,now)
  └─ lyricsFill({p,now}) --send-->  ipcMain 'lyrics:fill'
                                     └─ send 'lyrics:fill' ------------------> onLyricsFill(onFill)
歌词窗口改样式 lyricsStyle / lyricsWidth ---> ipcMain 'lyrics-ui-style'/'lyrics-ui-width'
                                     ├─ 合并保存 desktop-lyrics.json
                                     └─ send 'lyrics:style' ------------------> onLyricsStyle
```

- 歌词窗口侧（`app/lyrics.html`）：
  - 主窗口只推"锚点"，小窗用自身 rAF 在锚点间按折线模型 `evalPts()` 求值；若距最近锚点超过 340ms（暂停/切行间隙）则停止外推、停在最后一帧；
  - 悬停显示控制条：字号 −/+（14–96）、颜色（6 个预设）、宽度 ‹/›（每次 ±60，限 160–1800）、水平居中、关闭；
  - 任意位置按住拖动窗口（避开工具条按钮），通过 `lyrics:pos` 取初始坐标后用 `lyrics:move` 移动。
- 说明：`lyrics.html` 的 `render()` 保留了 `mode === 'words'` 的逐词渲染分支，但 `pushDesktopLyric` 当前恒发送 `mode: 'line'`，该分支依赖的 `t.words` 字段也从未被下发，因此逐词分支当前不会被执行，属预留/历史遗留代码。

### 7.6 实验性自动寻找歌词（LRCLIB）

- 仅在本地歌词缺失、且 `expAutoLyrics` 开启时触发；同一路径本次会话只尝试一次（`autoLyricsTried`），经 `waitMediaDuration()` 等时长就绪后再请求。
- 文件名解析：`parseTrackName` 支持 `歌手 - 歌曲名` 形式。
- 请求流程：先 `https://lrclib.net/api/get`（带 track_name/artist_name/duration）；未命中再 `https://lrclib.net/api/search`，按与媒体时长的差值排序，容差 `LRC_DURATION_TOLERANCE = 5s`。
- 安全清洗 `sanitizeAutoLyrics`：去控制字符、长度上限 200000、行数上限 3000、要求至少 40% 行以时间戳开头，否则拒绝。
- 网络层：`fetchJson` 使用 `credentials:'omit'`、`redirect:'error'`、`Accept: application/json`，并拒绝 > 1MB 的响应；请求 6s 超时。
- 成功后缓存到 `autoLyricCache` 并 toast `已联网获取歌词`；失败/不匹配则保持默认频谱页。

## 8. 键盘快捷键与鼠标交互

### 8.1 键盘快捷键

`onKey` 生效前提：未打开设置/信息弹窗，且焦点不在 `SELECT` / `INPUT` / `TEXTAREA` 上。

| 快捷键 | 作用 | 备注 |
| --- | --- | --- |
| `Ctrl/Cmd + O` | 打开文件 | — |
| `Ctrl/Cmd + Shift + O` | 打开文件夹 | — |
| `Space` | 播放/暂停 | 仅当事件目标为 `document.body` |
| `Enter` / `→` | 快进 `seekStep` 秒 | 默认 5 秒 |
| `←` | 后退 `seekStep` 秒 | — |
| `↑` | 快进 `seekStepLong` 秒 | 默认 60 秒 |
| `↓` | 后退 `seekStepLong` 秒 | — |
| `PageUp` | 快进 `seekStep × 6` 秒 | — |
| `PageDown` | 后退 `seekStep × 6` 秒 | — |
| `Home` | 回到开头 | — |
| `End` | 跳到末尾 | — |
| `n` / `N` | 下一项 | — |
| `p` / `P` | 上一项 | — |
| `f` / `F` | 全屏切换 | — |
| `m` / `M` | 静音切换 | — |
| `l` / `L` | 打开/关闭播放模式菜单 | — |
| `r` / `R` | 图片旋转 90° | 仅图片 |
| `+` / `=` | 图片放大；否则快进 `seekStep` 秒 | 图片优先 |
| `-` / `_` | 图片缩小；否则后退 `seekStep` 秒 | 图片优先 |
| `0` | 图片适应窗口 | 仅图片 |
| `i` / `I` | 图片放大 | 仅图片 |
| `o` / `O` | 图片缩小 | 仅图片 |
| `s` / `S` | 图片适应窗口 | 仅图片 |
| `Delete` | 从队列移除当前项 | 仅当有当前项 |
| `F11` | 全屏切换 | 由单独的 `window` 监听处理（非全屏时原生不触发） |

### 8.2 鼠标交互

| 区域 / 操作 | 行为 |
| --- | --- |
| 图片舞台 + `Ctrl` + 滚轮 | 缩放（`zoomToSmooth`，`passive:false`） |
| 图片舞台左键拖动 | 平移图片（更新 left/top） |
| 鹰眼图视野框按下拖动 | 移动主图视野 |
| 视频单击 | 播放/暂停 |
| 视频双击 | 全屏切换 |
| 视频按住水平拖动 | 快进/退 |
| 进度条 `pointermove` / `pointerdown` | 显示视频悬停缩略图 |
| 进度条 `pointerleave` | 隐藏缩略图 |
| 舞台滚轮（视频/音频） | 调音量 ±5；`Shift` + 滚轮改为快进/退 `seekStep` |
| 队列项拖拽 | 排序（内部拖动标记，不触发导入遮罩） |
| 顶栏空白处双击 | 最大化/还原（若目标不是按钮或品牌区） |
| 品牌图标双击 | 关闭窗口 |
| 全屏下鼠标靠近上/下边缘 | 显示对应工具栏；中间停留 2.5s 隐藏 |
| 弹窗遮罩点击空白 | 关闭设置 / 信息 / URL 弹窗 |

滚轮在控制条、顶栏、面板（`.panel`）或模态遮罩（`.modal-mask`）上时不处理（`onControls` 判定）。

## 9. 拖拽导入与悬停细节

- **拖放导入**：`document` 级 `dragover` 显示 `#drop-overlay`（"松开以加入播放队列"），`dragleave` 在移出窗口时隐藏，`drop` 处理导入。
  - 若 `dataTransfer.types` 含 `application/x-sylph-queue`（队列内部排序）则跳过。
  - 有本地文件：读取每个 `File.path` → `importPaths`。
  - 无本地文件：尝试 `text/uri-list` / `text/plain` 中的 URL，取第一条可归类成功的媒体链接入队；否则 toast `该链接不是支持的媒体格式`。
- **`importPaths`**：`getFileMeta` 校验每一项；目录经 `listDir(d, recursiveFolder)` 扫描；无法识别的文件计数并 toast `无法播放：N 个文件是二进制/不支持的格式，未加入队列`。
- **悬停提示**：图片旋转时 `showHint()` 显示"已旋转 X°"（受 `showHints` 控制，1600ms 后淡出）。
- **Toast**：`toast(msg)` 显示 1800ms。
- **URL 弹窗**：回车提交、Esc/点遮罩取消。

## 10. 设置项清单

设置面板按标签页分组（通用 / 图片 / 音乐 / 视频 / 实验性），定义来自 `SETTING_DEFS`；`theme` 为 `system` 时监听系统深浅变化实时刷新。

### 10.1 通用

| 键 | 标签 | 控件 | 说明 |
| --- | --- | --- | --- |
| `theme` | 界面主题 | 分段 | 跟随系统 / 深色 / 浅色 |
| `accentColor` | 主题色 | 取色器 + 重置 | 自定义主色（混白色生成 `--accent-2`） |
| `defaultVolume` | 默认音量 | 滑块 0–100 | 新播放项音量 |
| `defaultSpeed` | 默认播放速度 | 下拉 | 0.5×–2× |
| `playMode` | 播放模式 | 下拉 | 六种模式 |
| `autoNext` | 自动播放下一项 | 开关 | 媒体结束自动切换 |
| `rememberProgress` | 记忆播放进度 | 开关 | 断点续播 |
| `recursiveFolder` | 递归扫描文件夹 | 开关 | 添加文件夹时含子目录（作用于拖入 `listDir`） |
| `trayOnClose` | 关闭时后台播放 | 开关 | 关闭最小化到托盘 / 关闭即退出（写 `set-tray-on-close`） |
| `bgAlways` | 后台永远刷新 | 开关 | 关闭后台节流（同步 `set-background-throttle`） |
| `natQuiet` | 切换为默认深浅主题 | 开关 | 仅国庆彩蛋激活时显示 |

Windows 打包版在通用页额外显示"设为默认打开方式"按钮（调用 `setDefaultApp`）。

### 10.2 图片

| 键 | 标签 | 说明 |
| --- | --- | --- |
| `imgFit` | 图片适应方式 | 适应窗口 / 原始大小 / 填满 |
| `imgMap` | 图片鹰眼图 | 右下角显示整图与视野框 |
| `showHints` | 显示图片操作提示 | 旋转等提示 |

### 10.3 音乐

| 键 | 标签 | 说明 |
| --- | --- | --- |
| `lyricsEnabled` | 显示歌词 | 主开关；关闭时桌面歌词一并关闭 |
| `vizEnabled` | 音频可视化 | 频谱显示 |
| `lyricsLines` | 歌词显示行数 | 3–12 行 |
| `desktopLyrics` | 桌面歌词栏 | 置顶小窗；需先开启"显示歌词"（依赖时禁用） |

### 10.4 视频

| 键 | 标签 | 说明 |
| --- | --- | --- |
| `seekStep` | 方向键步进·短(秒) | 3/5/10/30 秒 |
| `seekStepLong` | 方向键步进·长(秒) | 30/60/120/300 秒 |
| `vidFit` | 视频适应方式 | 适应 / 填满 / 拉伸 |
| `picBrightness` | 画面亮度 | 50–150% |
| `picContrast` | 画面对比度 | 50–150% |
| `picSaturation` | 画面饱和度 | 0–200% |
| `videoTopmost` | 播放视频时窗口置顶 | 开关 |

### 10.5 实验性

| 键 | 标签 | 说明 |
| --- | --- | --- |
| `expSpeedSlider` | 倍速滑块 | 把倍速下拉换成连续滑块 |
| `speedMin` | 倍速滑块·最小值 | ≥ 0.05 |
| `speedMax` | 倍速滑块·最大值 | 由 `applySpeedControl` 校验，不小于最小值 |
| `expLyricsFill` | 歌词逐字渐变填充 | 逐字/逐词填充高亮；开启时会强制关闭后台节流以支持桌面歌词 |
| `expAutoLyrics` | 自动寻找缺失歌词 | LRCLIB 联网兜底 |
| `dlc` | 强制对齐 DLC | 仅 Windows；下载/打开/删除 DLC（`initDlcControl`） |

实验开关的联动：

- `lyricsEnabled` 关闭时强制关闭 `desktopLyrics`（就地禁用开关）。
- `expLyricsFill` 变化时调用 `Lyrics.applyFill()`；`bgAlways` / `desktopLyrics` / `expLyricsFill` 变化时同步 `set-background-throttle`（`bgThrottleAllowed()`：逐字填充需后台推送 → 关节流）。
- `expSpeedSlider` 变化时 `applySpeedControl()`。

## 11. 其他交互细节

- **国庆彩蛋**：双通道判定——真实系统日期为 10 月 1 日（`isOct1Today`，同步判定）+ `--101` 强制参数（`national-flag`，异步补齐）。任一成立即激活：主色改为中国红 `#e2231a` + 帝王金 `#ffd700`，显示 `#nat-banner` 横幅；`natQuiet` 开关可临时切回默认深浅主题。
- **主题与夜深切换**：`matchMedia('(prefers-color-scheme: dark)')` 的 `change` 监听在 `theme === 'system'` 时实时刷新；HTML 根节点的 `data-theme` 决定 CSS 变量（深/浅两套，定义于 `app/styles.css`）。
- **自定义标题栏**：最小化 / 最大化·还原 / 关闭按钮通过 `window-control` IPC；最大化图标随 `win-maximize-change` 在 SVG 圆角矩形与双矩形间切换。
- **文件信息面板**：显示名称、类型、路径、大小；视频附时长与分辨率，音频附时长，图片附分辨率。
- **强制对齐窗口**（`app/align.js` + `app/align.html`）：
  - 单文件：选择音频（可选歌词可不填，但运行前必须提供原歌词）、语言（自动检测/中/英/日/韩）、输出格式（增强逐字 / 简单逐行）、并行处理、调试日志；
  - 批量：选择文件夹（可选递归），自动找同名 `.lrc`，递归扫描并统计配对数量；
  - 进度：批量按完成比例显示进度条，单文件用不确定动画；
  - 保存：单文件"另存为"；批量弹窗选择"覆盖原歌词文件"或"输出到文件夹"，统一以 UTF-8（无 BOM）写出；
  - 关闭窗口即视为放弃本次处理，会结束仍在跑的引擎进程。

## 12. 相关页面

- 技术栈、窗口配置差异表与 IPC 通道清单：见 [桌面版架构](Desktop)
- 项目总览与移动端说明：见 [首页](Home)

[返回首页](Home)