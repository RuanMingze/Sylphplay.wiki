# Sylphplay 手机版交互逻辑

本文档说明 Sylphplay 手机版的界面结构、队列面板、三条媒体路径（音频 / 视频 / 图片）的交互、歌词系统、LRCLIB 联网歌词、设置页、手势清单以及媒体探测 / 抽帧 / 频谱等辅助逻辑。所有结论均来自 `mobile/` 目录下的真实源码。

---

## 一、界面结构（`lib/ui/app_shell.dart`）

### 1.1 整体布局

`AppShell` 对应桌面版 `index.html` 的顶栏 / 主舞台 / 控制条 / 队列面板 / 设置弹窗。页面由 `Scaffold` 承载，`body` 是一个 `Stack`：

```text
Scaffold
└── Stack
    ├── Column
    │   ├── _Topbar            # 顶栏（全屏且工具栏隐藏时以 AnimatedSize 220ms 收起）
    │   ├── _NatBanner         # 国庆横幅（nationalActive && !natQuiet 时显示）
    │   ├── Expanded → _Stage  # 主舞台（外层 GestureDetector 处理全屏栏切换）
    │   └── _ControlBar        # 控制条（全屏且工具栏隐藏时收起）
    ├── _QueueOverlay          # 队列面板（右侧滑出覆盖层，宽 340）
    └── _ToastLayer            # 提示层（底部浮出，AnimatedOpacity 240ms）
```

- `showChrome = !fullscreen || fsBarsVisible` 决定顶栏与控制条是否展开，二者用 `AnimatedSize(duration: 220ms)` 做收起 / 展开动画。
- 整棵子树再包一层 `SylphColorsScope` 与 `Theme(data: c.toThemeData())`，确保配色与主题在 Shell 内一致。
- `AppShellHost`（`InheritedWidget`）用于让顶栏「+」按钮触达 Shell 的 `_showAddMenu`。

### 1.2 顶栏（`_Topbar`）

- 左侧：应用图标 + 渐变着色的「Sylphplay」标题（`ShaderMask`，`accent2 → accent`）。
- 右侧四个按钮（`_IconBtn`）：
  - `plus`「添加文件 / 文件夹」（或仅「添加文件」）
  - `list`「播放队列」→ `toggleQueuePanel()`
  - 主题切换：当前 `dark` 显示太阳图标，否则月亮图标 → `toggleTheme()`
  - `gear`「设置」→ 打开设置页
- 顶栏四边均让开安全区（`safe.top/left/right`），适配 iOS 灵动岛 / 刘海。

### 1.3 主舞台切换（`_Stage`）

主舞台依据 `AppState.activeType` 切换视图：

| 条件 | 渲染 |
| --- | --- |
| `current < 0` 或 `type == null` | `_EmptyState`（空态：图标 + 「点按钮添加媒体文件」+ 选择文件 / 添加文件夹按钮） |
| `MediaType.image` | `ImageStageView` |
| `MediaType.video` | `VideoStageView(onToggleFullscreen)` |
| `MediaType.audio` | `AudioStageView` |

舞台外层 `GestureDetector` 的 `onTap` 调用 `_onStageTapForFullscreen`：仅在已全屏时切换工具栏显隐，并重置 / 取消自动隐藏计时。

### 1.4 全屏与自动隐藏（`FsAutoHide`）

- `_toggleFullscreen()`：切换 `AppState.setFullscreen`；进入全屏调用 `SystemChrome.setEnabledSystemUIMode(SystemUiMode.immersiveSticky)`，退出调用 `edgeToEdge`。
- `FsAutoHide`：触屏版对应桌面版 `FsAutoHide`。桌面靠鼠标靠近边缘显示，触屏改为「点击屏幕切换显示」，并在 `idleMs = 2500ms` 空闲后自动隐藏工具栏。

### 1.5 添加媒体（三种入口）

顶栏「+」弹出底部菜单（`_showAddMenu`）：

| 菜单项 | 行为 | 平台限制 |
| --- | --- | --- |
| 选择文件 | `FilePicker.pickFiles()` → 记录每个 path 的原始文件名 → `st.addLocalPaths(paths, names)` | 全平台 |
| 添加文件夹 | 先申请媒体权限 → `FilePicker.getDirectoryPath()` → `st.addLocalPaths([dir])` | 仅 Android（`_canPickFolder = Platform.isAndroid`） |
| 添加 URL | 弹窗输入 URL → `st.addUrl(url)` | 全平台 |

- `_ensureMediaPermission`：Android 上同时请求 `Permission.storage` + `audio` + `videos` + `photos` 两套权限（API ≤32 认 `storage`，API ≥33 认 `READ_MEDIA_*`），任一 `isGranted` / `isLimited` 即通过；永久拒绝则提示并 `openAppSettings()`。
- 之所以要「原始文件名兜底」：Android SAF 复制到缓存时可能让 `path` 丢失扩展名，需要 `names[path]` 交回 `MediaItem.fromPath` 的 `fallbackName` 判定类型。

### 1.6 控制条（`_ControlBar`）

控制条分两行：

- 第一行：类型标签 + 文件名（点击打开文件信息弹窗）+ 右侧控件。音频 / 视频时显示音量按钮、倍速按钮、播放模式按钮、文件信息按钮；音频额外显示「导入歌词」按钮；最右为全屏按钮。图片时只显示适应 / 信息等（第一行仅类型、文件名、全屏）。
- 第二行：图片时显示 `_ImageControls`；音视频时显示 `_TransportControls`；否则留白。

`_TransportControls`：上一项 / 播放暂停（圆形按钮）/ 下一项；下排为当前时间、`Slider` 进度条、总时长。拖动时用本地 `_dragVal` 预览，并在 `setSeeking(true/false)` 期间暂停 ticker 的位置同步，`onChangeEnd` 才真正 `seekTo`。

### 1.7 队列覆盖层与提示层

- `_QueueOverlay`：仅当 `queuePanelOpen` 为真时渲染。左侧黑色半透明点击区（点击关闭面板），右侧宽 `340` 的面板，内部为 `QueuePanel`，右缘 / 底部让开安全区。
- `_ToastLayer`：`Positioned` 于底部 `safe.bottom + 130`，`AnimatedOpacity(240ms)` 显隐，内容为 `st.toastMsg`。

### 1.8 页面导航

- 设置页是一条 `MaterialPageRoute(fullscreenDialog: true)`，进入时重新注入同一个 `AppState` 实例。
- 文件信息、音量 / 倍速 / 播放模式等均通过 `showDialog` / `showModalBottomSheet` 展示，配色自 `SylphColorsScope` 或 `resolveColors` 单独解析。

---

## 二、队列面板（`lib/ui/queue_panel.dart`）

`QueuePanel` 对应桌面版 `#queue-panel`；桌面为右侧推挤面板，触屏版改为右侧滑出覆盖层（容器由 `AppShell` 提供）。

### 2.1 头部与工具区

- 头部：标题「播放队列」+ 计数徽标（筛选中显示 `选中数/总数`）+ 四个分段按钮：
  - 列表视图（`queueView != 'grid'` 时高亮）→ `setQueueView('list')`
  - 缩略图网格（`queueView == 'grid'` 时高亮）→ `setQueueView('grid')`
  - 清空 → `clearQueue()`
  - 收起 → `setQueuePanelOpen(false)`
- 工具区：
  - 搜索框：绑定 `TextEditingController`，`onChanged: st.setQSearch`，有关键词时显示清除按钮。
  - 类型筛选：综合 / 图片 / 音乐 / 视频 → `setQFilter('all' | 'image' | 'audio' | 'video')`。

### 2.2 列表 / 网格数据源

列表与网格都基于 `st.filteredQueue()`，它返回 `List<({MediaItem it, int qi})>`，即「过滤后的条目 + 各自在真实队列中的索引 `qi`」。过滤规则：

- `qFilter != 'all'` 时按 `it.type.name` 匹配；
- `qSearch` 非空时按 `it.name.toLowerCase().contains(keyword)` 匹配。

### 2.3 列表视图（`_buildList`）

- `ReorderableListView.builder`，`buildDefaultDragHandles: false`，计数为过滤后的行数。
- 拖拽通过每项外层的 `ReorderableDelayedDragStartListener`（**长按**开始拖拽）实现；`key` 为 `'${it.path}#$qi'`。
- `onReorderItem(oldIndex, newIndex)`：源码注释指出 `onReorderItem` 已自动补偿「先移除 oldIndex 再插入」的索引偏移，因此这里**不再**手动做 `newIndex -= 1`；实现为 `st.reorderQueue(rows[oldIndex].qi, rows[ni].qi)`，其中 `ni = newIndex.clamp(0, rows.length - 1)`。
- 每行：类型图标 + 名称 + 「类型 · 体积」 + 移除按钮。
- 点击行 → `st.loadMedia(qi)`。
- 当前项行使用 `surface2` 底色与 `accent` 边框。

### 2.4 网格视图（`_buildGrid`）

- `GridView.builder`，固定 2 列，`mainAxisSpacing` / `crossAxisSpacing` 为 8，`childAspectRatio: 0.80`。
- 拖拽排序采用 `LongPressDraggable<int>`（`data: qi`）+ `DragTarget<int>`：
  - `onWillAcceptWithDetails`: `d.data != qi`（不能拖到自身）；
  - `onAcceptWithDetails`: `st.reorderQueue(d.data, qi)`；
  - 拖拽中 `feedback` 为半透明卡片（`Opacity 0.9`），`childWhenDragging` 为 `Opacity 0.35`，悬停目标边框加粗为 `accent`。
- 卡片：上部缩略图（占满，含移除按钮与当前播放标记），下部名称与「类型 · 体积」。点击卡片 → `st.loadMedia(qi)`。

### 2.5 缩略图（`_thumb`）

| 类型 | 缩略图来源 |
| --- | --- |
| 图片 | 远程 `Image.network`，本地 `Image.file`，失败回退图标 |
| 音频 | 直接使用类型图标 |
| 视频（本地） | 异步调用 `VideoThumbService.instance.frame(path)` 抽帧，返回 `Image.memory` |
| 视频（远程） | 直接图标（跨域视频无法抽帧） |

- 缓存 `Map<String, Uint8List?> _thumbs`（`null` 表示抽取失败，沿用图标）；`Set<String> _thumbBusy` 防重复触发。
- 抽帧时间点由原生侧统一决定：**前 25% 处**，避开开头黑屏，越界取中点。

---

## 三、三条媒体路径交互

### 3.1 音频（`lib/ui/audio_view.dart`）

`AudioStageView` 对应桌面版 `#view-audio`（封面 / 频谱 / 标题 / 元信息 / 歌词）。整体为居中的 `SingleChildScrollView`：

- **有歌词时**（`showLyricsView` 为真）：只显示标题 + 元信息 + 歌词区（`_LyricsBox`）。
- **无歌词时**：封面（`_Cover`，220×220，圆角 18，2px 边框，阴影）+ 频谱（`_Viz`）+ 标题 + 元信息。

交互相关：

- 封面 / 频谱不响应点击；播放控制位于全局控制条。
- 歌词区宽度 `min(860, 屏宽 * 0.94)`；频谱宽度 `min(760, 屏宽 * 0.92)`，高度 140。
- 歌词自动滚动：`_scrollToActive()` 按当前 `lyricActiveIdx` 计算目标偏移 `idx * 37 - viewport/2 + 18.5`，用 280ms `Curves.easeOut` 动画滚动；`viewport = 行数 × 37`。
- 频谱由 `VisualizerService.instance.bands` 流驱动，`initState` 订阅并 `start()`，`dispose` 取消订阅并 `stop()`。`vizEnabled` 关闭时传空列表（空频谱）。

频谱绘制（`_VizPainter`）：64 根柱，颜色渐变 `accent2 → accent`，基线保留 45%（`g = H * 0.45`），柱宽 `(W - 8) / 64`，圆角 3；无数据则不绘制（对应桌面版 `drawEmptyViz`，绝不伪造波形）。

### 3.2 视频（`lib/ui/video_view.dart`）

`VideoStageView` 对应桌面版 `#view-video` / `#video-el` / `#vid-pause-badge`。

- 未初始化（`controller == null` 或未 `isInitialized`）时显示「正在准备视频…」与 `CircularProgressIndicator`。
- 画面适配：由 `controller.value.size` 求宽高比（无效时默认 `16 / 9`），用 `FittedBox` 按 `vidFit` 映射：
  - `contain → BoxFit.contain`、`cover → BoxFit.cover`、`fill → BoxFit.fill`。
- 画面滤镜：仅当 `picBrightness` / `picContrast` / `picSaturation` 任一不为 100 时套 `ColorFiltered`，用 `_picFilterMatrix` 合成 CSS 顺序 `brightness · contrast · saturate` 的 4×5 仿射矩阵（`_mul` 做矩阵连乘）。
- 手势（`GestureDetector`）：
  - 单击 → `togglePlay()`
  - 双击 → `onToggleFullscreen`
  - 水平拖动 → 快进 / 快退：`target = (_dragStartPos + _dragDx / stageW * dur).clamp(0, dur)`，拖动中底部显示当前时间气泡。
- 暂停时中央显示半透明大播放图标（对应 `.vid-pause-badge`）。

### 3.3 图片（`lib/ui/image_view.dart`）

`ImageStageView` 对应桌面版 `#view-image` / `#image-stage` / `#img-map-wrap`。

- 图片解析：`_resolveFor` 按 `item.url` 选 `NetworkImage` 或 `FileImage`，通过 `ImageStreamListener` 拿到自然尺寸 `setImageNaturalSize(w, h)`；解码失败保持图标态，不覆盖自然尺寸。
- 舞台尺寸上报：`LayoutBuilder` 中 `setStageSize(w, h)`（对应 `clientWidth/clientHeight`）。
- 定位与变换：`Positioned(left: imgLeftPct% * w - dispW/2, top: imgTopPct% * h - dispH/2)`，内部 `Transform.rotate(imgRot) → Transform.scale(imgVz)`，`Image` 用 `BoxFit.fill`。
- 手势（`onScaleStart` / `onScaleUpdate`）：
  - `pointerCount >= 2`：双指捏合 → `zoomTo(_scaleStartZoom * d.scale)`。
  - `pointerCount < 2`：单指拖动 → `panImageBy(delta.dx, delta.dy)`。
- 底部提示与错误态：图片未解码时显示「正在解码…」，加载失败显示「无法显示该图片」。

**鹰眼图（`_EagleMap` / `_EaglePainter`）**：

- 仅当 `settings.imgMap` 开启且 `imgNatW > 0` 时显示，位于右下角 14px。
- 逻辑画布固定 200×120（`cw` / `ch`），几何由 `AppState.mapGeom()` 提供：`{dw, dh, rx, ry, wR, hR, nx, ny}`。
- 交互：`onTapDown` / `onPanStart` / `onPanUpdate` 把点击位置 clamp 到画布内后调用 `setImgViewportFromMap(px, py)`，主图视野框跟随移动。
- 绘制：先画整图缩略（`drawImageRect`，`FilterQuality.low`），再画当前视野框（填充 `accent` + 38 alpha，描边 2px `accent`）。

### 3.4 控制条中的音频 / 视频通用控件

| 控件 | 交互 |
| --- | --- |
| 播放 / 暂停 | 圆形按钮，`togglePlay()`；图标随 `playing` 切换 |
| 上一项 / 下一项 | `prev()` / `next()` |
| 进度条 | `Slider`，拖动预览 + `seekTo`；拖动期间 `setSeeking` |
| 音量按钮 | 点击弹出底部滑条（0~100），拖动实时 `setVolumeValue`，松手 `remember: true` 落盘；图标随音量切换（0 / <45 / 其它） |
| 倍速按钮 | 默认弹出底部菜单（0.5 / 0.75 / 1 / 1.25 / 1.5 / 2）；开启实验「倍速滑块」后改为连续滑块（范围 `speedMin`~`speedMax`） |
| 播放模式按钮 | 弹出底部菜单（6 种模式，可滚动），随机类模式图标用 accent 高亮 |
| 导入歌词（仅音频） | 见下文歌词系统 |
| 全屏按钮 | 切换全屏 |

---

## 四、歌词系统

### 4.1 LRC 解析（`lib/logic/lrc.dart`）

与桌面版 `renderer.js` 的 `Lyrics` / `lineFraction` / `lineBreakpoints` 完全同源。

**数据结构**：

```dart
class LyricWord { final double t; final String text; }   // 逐词时间戳
class LyricLine {
  final double t;             // 起始秒
  final String text;
  final List<LyricWord>? words; // 卡拉OK逐词；普通行为 null
  int group = 0;              // 双语/KaraOK 配对组号
}
```

**常量与正则**：

- `lyricPerChar = 0.5`：每字演唱估算秒数（填充节奏基准）。
- `_tsRe = RegExp(r'\[(\d{1,3}):(\d{1,2})(?:[.:](\d{1,3}))?\]([^\[]*)')`：匹配 `[mm:ss.xx]` / `[mm:ss:xx]` 并捕获其后文本（不含 `[`）。
- `_tsTestRe`：仅检测一行是否含有时间戳。

**`parseLrc(raw)` 算法**：

1. 按 `\r?\n` 分行；不含时间戳的行跳过。
2. 对每一行，用 `_tsRe.allMatches` 收集所有「时间戳 + 文本段」为 `segs`。
3. 时间换算：`t = min*60 + sec + frac / 10^(frac长度)`（小数部分仅当 `frac > 0` 时计入）。
4. 统计「真正带文字」的段（`text.trim()` 非空）：`nonEmpty`。
   - `nonEmpty.length >= 2`：视为**卡拉OK行**，输出**一行**，`text` 为所有段拼接（去空白），并附 `words`（仅含非空段）。
   - `nonEmpty.length == 1`：视为**普通行**，其之前的所有时间戳都指向同一段文字，**各出一行**（`k` 从 0 到该段下标）。
   - 全是空段：忽略。
5. 最终按时间 `t` 升序排序。

**`groupLyrics(lines)`**：相邻行起始时间差 `< 0.04s`（±40ms）归为一组（`group` 取组内首个下标），用于双语 / 卡拉OK 配对；否则自成一组。

**`lineFraction(line, nxt, time, mediaDuration)`**：计算单行填充进度 0~1。

- 卡拉OK行：按每个词的**真实时间戳**分段推进；词与词之间线性插值：`f = (time - w_t) / max(0.05, wEnd - w_t)`，累计到当前已完成字数，最终 `done / total`；`wEnd` 为下一词时间戳，最后一个词用 `nxt.t` 或 `lt + dur`。
- 普通行：在 `[行起点, min(行起点 + 按字数估算时长, 下一句起点)]` 内线性推进；若已唱到下一句（`time >= nxt.t`）则强制填满 1.0。
- 估算时长：`dur = max(0.4, min(chars * lyricPerChar, durLimit))`，其中 `chars` 为行文字长度（无文字时取 words 字数或 1），`durLimit = (mediaDuration>0 ? mediaDuration : 30) - lt`。

**`lineBreakpoints(line, nxt, mediaDuration)`**：生成「分段折线模型」`[[音频秒, 填充分数], ...]`，用于桌面歌词小窗式的锚点求值。

- 卡拉OK行：对每词加入两个点 `[word.t, done/total]` 与 `[wEnd, (done+len)/total]`。
- 普通行：`[lt, 0]`、`[segEnd, (segEnd-lt)/dur]`，若有下一句再补 `[max(segEnd, nxt.t), 1]`。

**`evalBreakpoints(pts, t)`**：在折线模型上按任意秒线性求值；`t` 早于首点返回首值，晚于末点返回末值，跨越两点则线性插值。

### 4.2 歌词状态与装载（`AppState`）

- `setLyrics(raw)`：`parseLrc` → 清空并填入 `lyricLines` → `groupLyrics` → 记录 `lyricCurPath = currentItem?.path` → 依当前位置 `_updateLyrics` → 通知。
- `clearLyrics()`：清空歌词与高亮。
- `importLyricsText(content)`：手动导入，直接 `setLyrics` 并提示「已导入歌词」。
- `_updateLyrics(time)`：线性扫描找到最后一个 `t <= time` 的行下标，取其 `group` 作为 `lyricActiveIdx`；仅当组号变化时 `notifyListeners()`。
- `autoLoadLyrics(item)`：见第五节。

**手动导入歌词的实现细节（`app_shell.dart`）**：

- 使用 `FilePicker.pickFile(type: FileType.any)`：Android SAF 按 MIME 过滤 `.lrc` 没有对应 MIME，用 `FileType.custom` 会让所有 lrc 变灰点不动，因此放开选择、拿到后自行校验内容（是否含 `[`）。
- 读字节自行解码 `_decodeLrcBytes`：先严格 UTF-8，失败落 GBK（`gbk.decode`，酷我等下载源多用 GBK），再失败用宽松 UTF-8（`allowMalformed: true`）保底。

### 4.3 逐字填充渲染（`audio_view.dart` 的 `_LyricsBox`）

- 容器高度 = `lyricsLines.clamp(3,12) * 37.0`，行高固定 37px（`itemExtent`）。
- 行样式：当前行（`active`）字号 17、`w700`、accent 色并放大 1.05；同组次级行（`sub`，译文）字号 15；其它行为 `textFaint`。文字用 `FittedBox(scaleDown)` 保证不溢出。
- **逐字填充**（实验开关 `expLyricsFill` 开启且为当前行时）：
  - 底层为淡色文本（`textFaint`），上层为 accent 色同文本，用 `ValueListenableBuilder<double>` + `ClipRect` + `_FillClipper` 按比例从左向右裁剪，实现「逐字填充高亮」。
  - `_FillClipper` 只改 `Rect` 触发重绘，不引起子级重新布局（相比 `Align(widthFactor:)` 每帧 layout 更顺滑）。
  - 进度 `_fill` 由**帧回调**（`createTicker`）驱动，而非跟随 `AppState` 的 250ms 计时器（后者仅 4 步/秒，肉眼会卡）；`_onFrame` 中用 `lineFraction(line, nxt, media.positionSec, media.durationSec)` 计算，`nxt` 取时间轴上紧随当前行之后的第一行。
  - `_syncTicker()`：仅在「开启填充 + 有当前行」时运行帧回调，其余情况停止并清零，避免白烧 CPU。

---

## 五、联网自动歌词（`lib/logic/auto_lyrics.dart`）

### 5.1 触发流程（`AppState.autoLoadLyrics`）

```text
if item.type != audio: return
clearLyrics()
若 _autoLyricCache[path] 命中 → 直接 setLyrics(cached)，结束
try findSidecarLrc(path)  # 本地同名 .lrc
   命中且 lyricCurPath != path → setLyrics，结束
若 settings.expAutoLyrics 且 !_autoLyricsTried.contains(path):
   _autoLyricsTried.add(path)
   dur = await _waitMediaDuration()          # 最多等待约 4s
   lrc = await fetchAutoLyrics(item.name, dur, log: debugPrint)
   命中且 lyricCurPath != path → 写入缓存 + setLyrics + 提示「已联网获取歌词」
```

- `_waitMediaDuration()`：若当前媒体已有 `duration > 1` 立即返回；否则最多轮询 16 次、每次间隔 250ms（约 4s），供时长匹配使用；仍拿不到则返回当前 `durationSec`。
- `applyLyricsVisibility()`：设置页「显示歌词」开关的实际效果 —— 开则对当前音频执行 `autoLoadLyrics`，关则 `clearLyrics`。
- 会话级去重：`_autoLyricsTried` 记录已联网尝试过（含失败）的 path，避免反复请求；`_autoLyricCache` 缓存成功结果。

### 5.2 本地 sidecar 歌词（`findSidecarLrc`）

- 远程路径（http/https）直接返回 `null`。
- 在音频同目录下按顺序查找：`<base>.lrc`、`<base>.LRC`、`<base>.Lrc`、`<base>.Lyric.lrc`。
- 读取字节后优先严格 UTF-8 解码，失败退回 `latin1`，并去掉首个 BOM（`\uFEFF`）。

### 5.3 LRCLIB 请求（`fetchAutoLyrics`）

1. **文件名解析（`parseTrackName`）**：去掉扩展名，按 `－` / `–` / `—` / `-` 分隔；两段及以上时第一段为 `artist`，其余用 `-` 连接为 `track`；否则 `artist` 为空、`track` 为整体。
2. **精确匹配 `/api/get`**：`GET https://lrclib.net/api/get`，参数：
   - `track_name`（必带）
   - `artist_name`（artist 非空时）
   - `duration`（目标时长取整后的整数秒；`durSec = round(targetDur)`，要求 `targetDur > 1`）
   - 从响应中取 `syncedLyrics` 字符串并 `sanitizeAutoLyrics`。
3. **触发候选搜索的条件**：`/api/get` 未命中，**或**其正文 `zhTradScore > 0`（标题简体但正文由上传者填繁体）。
4. **候选搜索 `/api/search`**：`GET https://lrclib.net/api/search`，参数 `track_name`、可选 `artist_name`；过滤 `syncedLyrics` 为字符串的候选。
   - 排序规则：先按简繁倾向 `zhTradScore` 升序（简体优先），简繁相当时再按与目标时长的偏差 `_durationDelta` 升序。
   - 选取：`firstWhere` 满足 `durSec == null || _durationDelta <= lrcDurationTolerance`，容差 `lrcDurationTolerance = 5` 秒。
   - 替换条件：候选经清洗后非空，且比 `/api/get` 结果更偏简体（`zhTradScore` 更小），才替换；否则保留 `/api/get` 结果。
5. **失败处理**：任一异常捕获后记录日志并返回 `null`，歌词保持缺失（回落频谱页）。

### 5.4 简繁判定（`zhTradScore`）

- 内置 `_zhVariantPairs` 简繁字形对照表（如 `爱愛`、`听聽`、`说說` … 共数十组）。
- `zhTradScore(text) = Σ(繁体字形出现次数 − 简体字形出现次数)`：`>0` 偏繁体，`<0` 偏简体。出现次数用 `split(ch).length - 1` 统计。

### 5.5 响应清洗与安全（`sanitizeAutoLyrics` / `_fetchJson`）

- `sanitizeAutoLyrics`：非字符串或长度 `> 200000` 返回 `null`；去控制字符（保留 `\n` `\t`）；按行过滤空行后，行数须在 `1..3000`；至少 **40% 的行**以 `[m:ss(.xx)]` 时间戳开头，否则判为垃圾 / 恶意内容返回 `null`。即使 API 被投毒，也只放行结构合法的纯 LRC。
- `_fetchJson`：
  - `followRedirects = false`（防 hosts 篡改后被改道）；
  - `Accept: application/json`；
  - `User-Agent: kHttpUserAgent = 'Sylphplay/1.0 (https://ruanftrix.cn)'`（LRCLIB 要求声明来源，缺失会被拒 —— 这也是自动歌词曾一直失败的原因）；
  - 不带 Cookie（`HttpClient` 默认）；`connectionTimeout = 6s`；
  - 非 2xx 直接返回 `null`；`Content-Length > 1MB` 或正文 `> 1MB` 拒绝；JSON 解析异常返回 `null`。

### 5.6 工具函数

- `normalizeDuration(d)`：`NaN` / 非有限 / `<=0` 归一为 `null`。
- `durationParam(d)`：秒转 LRCLIB 的整数 duration 参数（要求 `> 1`，返回 `max(1, round)`）。

---

## 六、设置页（`lib/ui/settings_page.dart`）

对应桌面版 `#settings` 弹窗（`SETTING_TABS` / `SETTING_DEFS`）。**移动端保留 5 个标签页**「通用 / 图片 / 音乐 / 视频 / 实验性」，并依移动端能力剔除了桌面专属项（注释明确：桌面歌词栏、托盘、后台永久刷新、窗口置顶、DLC）。

页面结构：`AppBar`（返回箭头 + 标题「设置」）+ 可横向滚动的 `TabBar` + `TabBarView` + 底部 `_footer`（左「Ruanftrix · Sylphplay」、右「完成」按钮）。

### 6.1 通用（general）

| 项 | 控件 | 说明 |
| --- | --- | --- |
| 界面主题 | 分段按钮 | 跟随系统 / 深色 / 浅色 |
| 主题色 | 取色块 + 重置 | 点击打开 HSV 调色弹窗（色相 / 饱和 / 明度），确定写回 `accentColor`；重置清空 |
| 默认音量 | 滑块 0~100 | 实时 `setVolumeValue`，松手 `remember: true` 落盘 |
| 默认播放速度 | 下拉 | 基准 0.5 / 0.75 / 1 / 1.25 / 1.5 / 2；若当前为自定义值会补一项 |
| 播放模式 | 下拉 | 6 种模式 |
| 自动播放下一项 | 开关 | `autoNext` |
| 记忆播放进度 | 开关 | `rememberProgress` |
| 递归扫描文件夹 | 开关 | 仅 Android 显示（`_canPickFolder`） |
| 切换为默认深浅主题 | 开关 | 仅国庆彩蛋激活时显示（`natQuiet`） |

### 6.2 图片（image）

| 项 | 控件 | 说明 |
| --- | --- | --- |
| 图片适应方式 | 下拉 | 适应窗口 / 原始大小 / 填满 |
| 图片鹰眼图 | 开关 | `imgMap` |
| 显示图片操作提示 | 开关 | `showHints` |

### 6.3 音乐（music）

| 项 | 控件 | 说明 |
| --- | --- | --- |
| 显示歌词 | 开关 | 切换后调用 `applyLyricsVisibility()` |
| 音频可视化 | 开关 | `vizEnabled`；无可用歌词或关闭显示歌词时也显示频谱（属正常现象） |
| 歌词显示行数 | 滑块 3~12 | `lyricsLines`，9 个等分档 |

### 6.4 视频（video）

| 项 | 控件 | 说明 |
| --- | --- | --- |
| 方向键步进·短(秒) | 下拉 | 3 / 5 / 10 / 30 秒（标注 `←→ 快进/退`） |
| 方向键步进·长(秒) | 下拉 | 30 / 60 / 120 / 300 秒（标注 `↑↓ 快进/退`） |
| 视频适应方式 | 下拉 | 适应 / 填满 / 拉伸 |
| 画面亮度 | 滑块 50~150 | `picBrightness` |
| 画面对比度 | 滑块 50~150 | `picContrast` |
| 画面饱和度 | 滑块 0~200 | `picSaturation` |

> 说明：`seekStep` / `seekStepLong` 在设置项中标注为「方向键步进」，但当前手机版代码中没有任何键盘事件监听（全量检索未发现 `LogicalKeyboardKey` / `RawKeyboard` / `Shortcuts` / `KeyEvent` 等用法），这两个设置值目前仅在设置页与模型层读写、未接入实际播放逻辑，因此在当前版本中尚不产生实际效果。

### 6.5 实验性（experimental）

| 项 | 控件 | 说明 |
| --- | --- | --- |
| 实验：倍速滑块 | 开关 | `expSpeedSlider`。把控制条里的倍速下拉换成连续滑块（可自定义范围） |
| 倍速滑块·最小值 | 数字输入 | `speedMin`，输入解析为 `double` 且 `>= 0.05` 才生效 |
| 倍速滑块·最大值 | 数字输入 | `speedMax`，同上 |
| 实验：歌词逐字渐变填充 | 开关 | `expLyricsFill`。歌词逐条播放，当前行文字自左向右逐字填充高亮（非卡拉OK歌词也生效） |
| 实验：自动寻找缺失歌词 | 开关 | `expAutoLyrics`。本地歌词缺失时联网从 LRCLIB（免费、无需账户）查找，并要求歌词版本与歌曲时长匹配；未找到或失败则保持频谱页 |

### 6.6 底部

固定 footer：左侧「Ruanftrix · Sylphplay」，右侧「完成」按钮（`Navigator.maybePop`）；底部内边距叠加安全区。

---

## 七、手势交互清单

| 场景 | 手势 | 效果 | 源码位置 |
| --- | --- | --- | --- |
| 主舞台（已全屏） | 单击 | 切换工具栏显隐，并重置自动隐藏计时 | `app_shell.dart` `_onStageTapForFullscreen` |
| 队列列表视图 | 长按拖动 | 拖拽排序（`ReorderableDelayedDragStartListener`） | `queue_panel.dart` `_buildList` |
| 队列列表视图 | 单击行 | 播放该项 | 同上 |
| 队列网格视图 | 长按拖动 | 拖拽排序（`LongPressDraggable` + `DragTarget`） | `queue_panel.dart` `_buildGrid` |
| 队列网格视图 | 单击卡片 | 播放该项 | 同上 |
| 视频画面 | 单击 | 播放 / 暂停 | `video_view.dart` |
| 视频画面 | 双击 | 切换全屏 | `video_view.dart` |
| 视频画面 | 水平拖动 | 按拖动位移快进 / 快退 | `video_view.dart` |
| 图片舞台 | 双指捏合 | 缩放（`zoomTo`） | `image_view.dart` `onScaleUpdate` |
| 图片舞台 | 单指拖动 | 平移（`panImageBy`） | 同上 |
| 鹰眼图 | 单击 / 拖动 | 移动主图视野框（`setImgViewportFromMap`） | `image_view.dart` `_EagleMap` |
| 控制条进度条 | 拖动 | 预览并 seek 到目标位置 | `app_shell.dart` `_TransportControls` |
| 音量按钮 | 单击 | 弹出音量底部滑条 | `app_shell.dart` `_VolumeButton` |
| 倍速 / 模式按钮 | 单击 | 弹出底部菜单或滑块 | `app_shell.dart` `_SpeedButton` / `_ModeButton` |
| 队列面板左侧遮罩 | 单击 | 关闭队列面板 | `app_shell.dart` `_QueueOverlay` |
| 歌词区 | 自动滚动 | 当前行变化时滚动居中（无手动手势） | `audio_view.dart` `_scrollToActive` |

---

## 八、其他逻辑

### 8.1 媒体探测（`lib/logic/media_probe.dart`）

- `MediaProbeService` 为单例，通过 `MethodChannel('sylph/probe')` 调用原生方法 `kind`。
- 仅在 Android 可用（`available => Platform.isAndroid`）。
- 用途：扩展名不可用时按内容嗅探类型。Android SAF 把文件复制到缓存时会把名字换成 MediaStore 的 title（例如 `周杰伦-搁浅.mp3` 变成 `搁浅`，扩展名彻底丢失），此时交给原生解码器（`MediaMetadataRetriever → BitmapFactory`）判定；判定失败返回 `null`，调用方按「不支持」处理，不猜测类型。
- 调用点：`AppState.addLocalPaths` 中当 `MediaItem.fromPath` 返回 `null` 时兜底。

### 8.2 视频抽帧（`lib/logic/video_thumb.dart`）

- `VideoThumbService` 单例，`MethodChannel('sylph/thumb')`，方法 `frame`（参数 `path`、`atMs`）。
- 仅在 Android 可用。
- 抽帧时间由原生侧统一决定：**前 25% 处**，避开开头黑屏，越界取中点；`atMs` 传 0 或不传时走该规则。
- 返回 JPEG 字节（`Uint8List?`），失败或不支持返回 `null`（UI 退化为图标）。
- 采用原生 `MediaMetadataRetriever`，不再依赖已停止维护的 `video_thumbnail`（其 `android/build.gradle` 引用了 Gradle 9 已移除的 `jcenter()`）。

### 8.3 音频频谱（`lib/logic/visualizer.dart`）

- `VisualizerService` 单例，`MethodChannel('sylph/visualizer')` + `EventChannel('sylph/visualizer/bands')`。
- 仅在 Android 可用。通过平台通道把 Android `Visualizer` 的频域数据（**64 段，0~1 归一化**）推上来。
- `bands` 为广播流，映射为 `List<double>`；`start()` / `stop()` 控制原生采集。
- 设备 / 权限不支持时保持空频谱，与桌面版 `drawEmptyViz` 一致，绝不绘制伪造波形。

### 8.4 打开文件与 URL 的类型判定

- `addLocalPaths(paths, {names})`：目录走 `_listDir`（可用 `recursiveFolder` 递归、`followLinks: false`，按路径小写排序）；文件走 `MediaItem.fromPath`，扩展名不可用时用 `MediaProbeService.instance.kind` 兜底；无效文件计数并在最后提示。
- `_listDir` 失败时不再静默：`lastScanError` 记录原因（多为缺少存储权限），供 UI 提示。
- `addUrl(url)`：`MediaItem.fromUrl` 失败时，用 `_probeUrlType` 发 **HEAD** 请求探测 `Content-Type`（`audio/` / `video/` / `image/` 前缀判定，`connectionTimeout 6s`、`followRedirects = false`、带 `kHttpUserAgent`），成功则据 URL 末段构造远程条目；仍无法判定则提示「不支持该 URL 的媒体格式」。
- `addToQueue`：按 `path` 去重，新增后立即 `loadMedia(added.first)` 播放 / 显示第一项，并提示「已添加 N 项到队列」；全部重复时提示「所选内容已在队列中」。

### 8.5 队列增删与排序的索引修正

- `removeFromQueue(i)`：删除后若队列空则 `stopAll` + `showEmpty`；若删的是当前项则加载 `min(i, len-1)`；若删的项在当前项之前则 `current--`。
- `reorderQueue(from, to)`：`removeAt` + `insert` 后修正 `current`：`current == from → to`；`from < current <= to → current--`；`to <= current < from → current++`。
- 这些修正保证拖拽 / 删除后「当前播放项」仍指向正确条目。

### 8.6 播放模式与结束逻辑

- `next()`：智能随机用洗牌袋（Fisher-Yates，排除当前项，走完重建）；普通随机随机取不同于当前的项；否则顺序 +1；到末尾时按模式决定回到开头（`all`）或提示「队列已播放完毕」并暂停。
- `prev()`：播放超过 3 秒回到开头，否则上一项（到头回到末项）。
- `_onEnded()`（由 ticker 触发）：`one` 单曲重播，`off` 回开头停住，其余按 `autoNext` 决定 `next()` 或回开头停住。

---

## 九、与桌面版的功能对齐与手机版特有约束

### 9.1 已对齐的部分

源码注释表明以下逻辑与桌面版同源 / 等价：

- LRC 解析与逐字填充（`lrc.dart` 与 `renderer.js` 的 `Lyrics` / `lineFraction` / `lineBreakpoints` 完全同源）。
- 播放模式（`PlayMode` 对应桌面版 `MODES`）、设置默认值与旧值迁移（对应 `DEFAULT_SETTINGS` / `loadSettings`）。
- 队列持久化 key（`sylph:queue` / `sylph:qview` / `sylph:qfilter` / `sylph:progress`）与 `localStorage` 同名。
- 音量渐变（`FadeCtl` 对应桌面版 `FadeCtl` / `fadeVol`）、队列拖拽排序索引修正、断点续播条件（`p > 2 && p < dur - 1`）。
- 视频抽帧（对应桌面版 `captureVideoThumb`）、文件信息弹窗（对应 `openInfo()`）、频谱空态（对应 `drawEmptyViz`）。
- 颜色令牌对应 `styles.css` 的 `:root[data-theme]`。

### 9.2 移动端特有的能力替换

| 桌面版 | 手机版实现 |
| --- | --- |
| 鼠标靠近边缘显示工具栏 | 触屏点击切换 + 2.5s 自动隐藏（`FsAutoHide`） |
| 滚轮 + Ctrl 缩放、鼠标拖动平移 | 双指捏合缩放、单指拖动平移 |
| CSS `filter: brightness/contrast/saturate` | `ColorFilter.matrix` 合成 4×5 仿射矩阵 |
| WebAudio `AnalyserNode` | Android `Visualizer` 平台通道（64 段） |
| Electron 直接读文件名分类 | Android SAF 需内容嗅探兜底（`MediaProbeService`） |
| `video_thumbnail`（已停止维护） | Android 原生 `MediaMetadataRetriever` 抽帧 |

### 9.3 手机版特有约束 / 与桌面版的差异

- **平台限定（Android only）**：`media_probe`、`video_thumb`、`visualizer`、`_canPickFolder`、媒体权限申请均以 `Platform.isAndroid` 判定；iOS 上这些能力不可用（`available` 为 false）。
- **iOS 无「添加文件夹」**：iOS 沙盒限制、无分区扫描权限，`_canPickFolder` 为 false，入口与设置项被隐藏。
- **远程视频无缩略图**：跨域视频无法抽帧，网格视图显示类型图标。
- **远程路径无 sidecar 歌词**：`findSidecarLrc` 对 http/https 直接返回 `null`。
- **实验性开关的临时性**：`expLyricsFill`（逐字渐变）与 `expAutoLyrics`（联网歌词）默认关闭，属实验功能。
- **debugPrint 日志**：自动歌词的诊断日志通过 `debugPrint` 输出，由 `app_state.dart` 在调用 `fetchAutoLyrics` 时作为 `log` 回调传入，`auto_lyrics.dart` 在请求失败、HTTP 非 2xx、响应超限等分支调用。
- **桌面专属项被剔除**：桌面歌词栏、托盘、后台永久刷新、窗口置顶、DLC 在移动端不提供（源码注释明确）。
- `http` 依赖已在 `pubspec.yaml` 中声明，但 `mobile/lib` 下没有任何 `package:http` 的 import，当前未被使用。

---

[返回首页](Home)