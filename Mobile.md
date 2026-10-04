# Sylphplay 手机版架构

本文档说明 Sylphplay 手机版（`mobile/` 目录，包名 `sylphplay_mobile`）的技术栈、启动流程、状态管理、数据模型、模块划分、播放句柄封装与主题系统。手机版以 Flutter 实现，业务逻辑与桌面版（Electron + `app/renderer.js`）同源，代码注释中大量标注了「对应桌面版 XXX」的映射关系。

> 说明：本文所有结论均来自 `mobile/` 目录下的真实源码。

---

## 一、技术栈与依赖

### 1.1 工程元信息

| 项目 | 值 |
| --- | --- |
| 包名（`name`） | `sylphplay_mobile` |
| 描述 | Sylphplay 手机版 — Ruanftrix |
| 版本（`version`） | `1.0.0+1` |
| `publish_to` | `none`（不发布到 pub.dev） |
| Dart SDK 约束 | `>=3.4.0 <4.0.0` |
| Flutter 版本 | `>=3.47.0 <3.52.0` |
| Material 设计 | `uses-material-design: true` |
| 资源（`assets`） | `assets/icon.png` |

### 1.2 依赖清单

以下表格来自 `pubspec.yaml`。

| 包名 | 版本约束 | 用途 |
| --- | --- | --- |
| `flutter` | `sdk` | Flutter SDK 本体 |
| `just_audio` | `^0.9.40` | 音频播放（音乐） |
| `video_player` | `^2.9.2` | 视频播放 |
| `shared_preferences` | `^2.3.2` | 本地持久化，对应桌面版 `localStorage` 的 `sylph:settings` / `sylph:queue` / `sylph:qview` / `sylph:qfilter` / `sylph:progress` |
| `file_picker` | `^13.1.0` | 文件 / 文件夹选择 |
| `permission_handler` | `^11.3.1` | 运行时权限（扫描本地媒体目录，Android 13+ 为 `READ_MEDIA_*`） |
| `http` | `^1.2.2` | 网络歌词（LRCLIB） |
| `path` | `^1.9.0` | 路径处理（扩展名、基名、目录名） |
| `fast_gbk` | `^1.0.0` | GBK 解码。歌词多为 GBK（酷我等下载源），Dart 无内置 GBK 解码，用它兜底 |
| `font_awesome_flutter` | `^11.0.0` | Font Awesome 图标（项目约定禁用 emoji） |
| `provider` | `^6.1.2` | 状态管理注入（`ChangeNotifierProvider`） |
| `just_audio_background` | `^0.0.1-beta.17` | 后台播放 + 锁屏 / 通知栏 / 耳机按键控制（内部基于 `audio_service`） |
| `audio_session` | `^0.1.25` | 配置音频会话；iOS 必须设为 `playback` 类别才允许后台音频 |

开发依赖：

| 包名 | 版本约束 | 用途 |
| --- | --- | --- |
| `flutter_lints` | `^4.0.0` | 官方 lint 规则集（`dev_dependencies`） |

> 注意：`pubspec.yaml` 中声明了 `http` 依赖，但网络歌词模块 `lib/logic/auto_lyrics.dart` 实际使用的是 `dart:io` 的 `HttpClient`，而非 `http` 包。经全量检索，`mobile/lib` 下没有任何 `package:http` 的 import，即该依赖当前未被使用，属声明后未引用的预留依赖。

---

## 二、应用启动流程（`lib/main.dart`）

`main.dart` 的启动顺序严格如下（顺序对后台播放至关重要）：

1. `WidgetsFlutterBinding.ensureInitialized()`：先初始化 Flutter 引擎绑定，之后才能调用平台通道（`SharedPreferences`、`JustAudioBackground`、`AudioSession`）。
2. `JustAudioBackground.init(...)`：必须**在创建 `AudioPlayer` 之前**调用，它负责接管通知栏 / 锁屏 / 耳机按键，并让 Android 起前台服务。参数：
   - `androidNotificationChannelId`: `cn.ruanftrix.sylphplay_mobile.channel.audio`
   - `androidNotificationChannelName`: `Sylphplay 播放`
   - `androidNotificationOngoing`: `true`
3. 音频会话配置：
   ```dart
   final session = await AudioSession.instance;
   await session.configure(const AudioSessionConfiguration.music());
   ```
   `AudioSessionConfiguration.music()` 即 `playback` 类别 —— iOS 上这是后台音频能持续播放的前提，同时让静音键拨到静音时不再掐断 App 播放。
4. 构造并初始化状态：
   ```dart
   final state = AppState();
   await state.init();
   runApp(SylphApp(state: state));
   ```

### 2.1 依赖注入（Provider）

- `SylphApp` 是一个 `StatelessWidget`，通过 `ChangeNotifierProvider<AppState>.value` 把已经初始化好的 `AppState` 实例注入 Widget 树，子节点为 `_ThemedApp`。
- `_ThemedApp` 内 `context.watch<AppState>()` 监听状态，读取平台亮度 `platformBrightness`，调用 `resolveColors(settings, systemDark, nationalActive)` 计算当前配色，然后构建 `MaterialApp`：
  - `title: 'Sylphplay'`，`debugShowCheckedModeBanner: false`
  - `theme: c.toThemeData()`
  - `builder`: 用 `SylphColorsScope` 包裹子节点，把当前配色提升到 `MaterialApp` 层，使弹窗 / 底部弹层等 Navigator overlay 也能取到 `SylphColorsScope` 与对应主题（否则会退回默认浅色主题）
  - `home: const AppShell()`
- 设置页是一条新的 `MaterialPageRoute`（`fullscreenDialog: true`），进入时会**重新注入同一个 `AppState` 实例**（`ChangeNotifierProvider<AppState>.value`），保证读写的是同一份状态。

---

## 三、状态管理架构（`lib/state/app_state.dart`）

`AppState extends ChangeNotifier`，是全局唯一的状态容器，对应桌面版 `renderer.js` 的 `S` 与 `Lyrics` 及其全部业务逻辑。所有 UI 通过 `provider` 的 `watch` / `read` 访问。

### 3.1 顶层常量

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `_kQueue` | `sylph:queue` | 队列持久化 key |
| `_kQView` | `sylph:qview` | 队列视图模式持久化 key |
| `_kQFilter` | `sylph:qfilter` | 队列类型筛选持久化 key |
| `_kProgress` | `sylph:progress` | 断点续播持久化 key |
| `kFxOutMs` | `360` | 淡出（渐变）时长（毫秒） |
| `kFxInMs` | `300` | 淡入（渐变）时长（毫秒） |

### 3.2 字段清单

公共字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `settings` | `AppSettings` | 应用设置，默认 `AppSettings()` |
| `queue` | `List<MediaItem>` | 播放队列 |
| `current` | `int` | 当前项下标，`-1` 表示无 |
| `playing` | `bool` | 是否正在播放 |
| `queueView` | `String` | `list` 或 `grid`，默认 `list` |
| `queuePanelOpen` | `bool` | 队列面板是否展开 |
| `fullscreen` | `bool` | 是否处于全屏（沉浸）模式 |
| `fsBarsVisible` | `bool` | 全屏时工具栏是否可见（对应 `fs-top-show` / `fs-bottom-show` 合并态） |
| `toastMsg` | `String?` | 当前提示文本 |
| `qSearch` | `String` | 队列搜索词 |
| `qFilter` | `String` | 类型筛选：`all` / `image` / `audio` / `video` |
| `imgZoom` | `double` | 图片缩放，默认 1 |
| `imgRot` | `int` | 图片旋转角度，默认 0 |
| `imgFitActive` | `bool` | 是否处于「适应窗口」态，默认 true |
| `imgLeftPct` | `double` | 图片中心横向百分位，默认 50 |
| `imgTopPct` | `double` | 图片中心纵向百分位，默认 50 |
| `imgNatW` / `imgNatH` | `int` | 图片原始宽高 |
| `stageW` / `stageH` | `double` | 舞台（视口）尺寸 |
| `lyricLines` | `List<LyricLine>` | 已解析歌词行 |
| `lyricActiveIdx` | `int` | 当前高亮歌词组下标，`-1` 表示无 |
| `lyricCurPath` | `String?` | 当前歌词对应的媒体路径 |
| `nationalForce` | `bool` | 国庆彩蛋强制开关（编译期注入） |
| `audioHandle` | `AudioHandle` | 音频句柄（始终存在，单例） |
| `videoHandle` | `VideoHandle?` | 视频句柄（用到时创建，切换视频时销毁重建） |
| `media` | `MediaHandle?` | 当前媒体句柄（音频或视频），图片时为 `null` |
| `lastScanError` | `String?` | 最近一次目录扫描失败原因 |

私有字段（仅内部使用）：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `_autoLyricsTried` | `Set<String>` | 本会话已联网尝试且失败的路径，避免反复请求 |
| `_autoLyricCache` | `Map<String, String>` | 联网成功的 LRC 缓存 |
| `_switchFadeActive` / `_switchFadeTarget` | `bool` / `int?` | 渐变切换状态与目标下标 |
| `_pausingFade` | `bool` | 是否正在淡出暂停 |
| `_fade` | `FadeCtl` | 音量渐变控制器 |
| `_playerSub` | `StreamSubscription<PlayerState>?` | 播放器状态订阅 |
| `_shuffleBag` / `_shuffleBagPos` | `List<int>?` / `int?` | 智能随机用的洗牌袋及游标 |
| `_ticker` | `Timer?` | 250ms 主时钟 |
| `_progressTimer` | `Timer?` | 进度保存节流计时器 |
| `_seeking` | `bool` | 是否正在拖动进度条 |
| `_endedFired` | `bool` | 本曲是否已触发结束逻辑（防重复） |
| `_queueRestored` | `bool` | 队列是否已从持久化恢复（保护首次写入） |
| `_toastTimer` | `Timer?` | 提示自动消失计时器 |

### 3.3 派生 getter

| getter | 含义 |
| --- | --- |
| `nationalActive` | `_isOct1Today() || nationalForce`；`_isOct1Today()` 判断本地日期是否为 10 月 1 日 |
| `currentItem` | 当前队列项，越界返回 `null` |
| `activeType` | 当前项媒体类型 |
| `positionSec` / `durationSec` | 来自 `media` 的位置 / 时长（无媒体时为 0） |
| `showLyricsView` | `lyricLines.isNotEmpty` |

### 3.4 初始化顺序（`init()`）

```text
settings = await SettingsStore.load();                 // 读取 sylph:settings
nationalForce = String.fromEnvironment('SYLPH_NATIONAL') == '101';  // --101 编译期注入
await _restoreQueue();                                 // 读取 sylph:queue
sp = await SharedPreferences.getInstance();
queueView = (sylph:qview == 'grid') ? 'grid' : 'list';
qFilter   = 合法值(all/image/audio/video) ? 保存值 : 'all';
queuePanelOpen = queue.isNotEmpty;                     // 队列非空则自动展开
_startTicker();                                        // 启动 250ms 主时钟
_bindPlayerState();                                    // 订阅播放器状态
_applySpeed();                                         // 应用全局速度
notifyListeners();
```

- **国庆彩蛋**通过 `String.fromEnvironment('SYLPH_NATIONAL')` 在编译期注入，值等于 `101` 时 `nationalForce = true`。
- `_bindPlayerState()` 订阅 `audioHandle.player.playerStateStream`：当媒体是音频、且非 `completed` 状态时，把外部（通知栏 / 锁屏 / 耳机键）的播放 / 暂停变化同步回 `playing`，并清除可能残留的 `_pausingFade`。**自然播完（`completed`）不在此处理**，留给 ticker 的 `_onEnded`，否则会破坏自动下一首。
- `dispose()` 会取消 `_playerSub`、`_ticker`、`_progressTimer`、`_toastTimer`，并释放 `audioHandle` 与 `videoHandle`。

### 3.5 主时钟与断点续播

- `_startTicker()`：`Timer.periodic(250ms)` 调用 `_tick()`。
- `_tick()` 逻辑：
  - 若不在拖动（`!_seeking`），同步 `playing = m.playing`；若开启 `rememberProgress` 且位置有效，用 1500ms 的 `_progressTimer` **节流**保存进度。
  - 当 `dur > 0 && pos >= dur - 0.25 && !_endedFired` 时触发 `_onEnded()`。
  - 若存在歌词，调用 `_updateLyrics(pos)` 更新高亮组。
  - 每次 `notifyListeners()`。
- 断点续播（`_getSavedProgress` / `_saveProgress` / `_restoreProgress`）：
  - 存储结构：JSON 对象 `{ "<path>": <秒> }`。
  - 写入条件：`path` 非空且 `sec >= 3`；写入时最多保留 400 条，避免无限膨胀。
  - 恢复条件：开启 `rememberProgress`、媒体有时长、`dur > 3`，且保存值满足 `2 < p < dur - 1`。

### 3.6 持久化方案汇总

| 存储 key | 存储内容 | 读写位置 |
| --- | --- | --- |
| `sylph:settings` | `AppSettings.toJson()` 的 JSON 字符串 | `SettingsStore.load()` / `SettingsStore.save()` |
| `sylph:queue` | `List<MediaItem>` 序列化后的 JSON 数组 | `_restoreQueue()` / `_saveQueue()` |
| `sylph:qview` | `'list'` 或 `'grid'` | `init()` / `setQueueView()` |
| `sylph:qfilter` | `all` / `image` / `audio` / `video` | `init()` / `setQFilter()` |
| `sylph:progress` | `{path: 秒}` JSON 对象 | `_getSavedProgress()` / `_saveProgress()` |

> 注意：`current`（当前项下标）**不会**被持久化。队列恢复后 `current` 仍为 `-1`，需要用户重新选择。

---

## 四、数据模型

### 4.1 `MediaType` 与扩展名分类（`lib/models/media_item.dart`）

```dart
enum MediaType { image, video, audio }
```

`MediaExt` 按扩展名分类（与桌面版 `main.js` 的 `MEDIA_EXT` 保持一致）：

| 类型 | 扩展名 |
| --- | --- |
| 图片 | `jpg`, `jpeg`, `png`, `gif`, `webp`, `bmp`, `avif`, `jpg2`, `j2k`, `jpf`, `ico`, `jfif` |
| 视频 | `mp4`, `webm`, `mkv`, `mov`, `m4v`, `ogv`, `avi`, `mpg`, `mpeg`, `3gp`, `3g2`, `ts`, `m2ts` |
| 音频 | `mp3`, `wav`, `ogg`, `oga`, `opus`, `m4a`, `aac`, `flac`, `wma`, `weba`, `amr`, `mid`, `midi` |

### 4.2 `MediaItem` 字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `path` | `String` | 必填 | 本地路径或远程 URL |
| `name` | `String` | 必填 | 显示名 |
| `type` | `MediaType` | 必填 | 媒体类型 |
| `size` | `int` | `0` | 体积（字节） |
| `url` | `bool` | `false` | 是否为远程 URL 条目，影响是否走本地文件路径 |

构造 / 解析方法：

- `fromPath(path, {fallbackName})`：按扩展名分类；若 `path` 无扩展名则用 `fallbackName` 兜底（Android SAF 复制到缓存可能丢扩展名）；分类失败返回 `null`。
- `fromUrl(url, {size})`：解析 URL 末段扩展名分类；失败返回 `null`。
- `fromJson(raw)`：从持久化恢复，`path` 为空或类型非法返回 `null`。
- `toJson()`：输出 `path` / `name` / `type`（`enum.name`）/ `size` / `url`。

辅助函数：

- `TypeMeta`：类型到中文名映射（图片 / 视频 / 音乐）。
- `humanSize(int?)`：人类可读体积（B / KB / MB / GB / TB）。
- `fmtTime(num)`：秒格式化为 `m:ss` 或 `h:mm:ss`。

### 4.3 `AppSettings` 字段与默认值（`lib/models/app_settings.dart`）

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `theme` | `String` | `'system'` | `system` / `dark` / `light` |
| `defaultVolume` | `int` | `80` | 默认音量（0~100） |
| `defaultSpeed` | `double` | `1` | 默认播放速度 |
| `playMode` | `PlayMode` | `PlayMode.all` | 播放模式 |
| `autoNext` | `bool` | `true` | 自动播放下一项 |
| `imgFit` | `ImgFit` | `ImgFit.contain` | 图片适应方式 |
| `imgMap` | `bool` | `false` | 图片鹰眼图 |
| `vizEnabled` | `bool` | `true` | 音频可视化 |
| `recursiveFolder` | `bool` | `true` | 递归扫描文件夹（仅 Android 显示） |
| `showHints` | `bool` | `true` | 显示操作提示 |
| `seekStep` | `int` | `5` | 方向键短步进（秒） |
| `seekStepLong` | `int` | `60` | 方向键长步进（秒） |
| `picBrightness` | `int` | `100` | 画面亮度（%） |
| `picContrast` | `int` | `100` | 画面对比度（%） |
| `picSaturation` | `int` | `100` | 画面饱和度（%） |
| `vidFit` | `VidFit` | `VidFit.contain` | 视频适应方式 |
| `rememberProgress` | `bool` | `true` | 记忆播放进度 |
| `lyricsLines` | `int` | `7` | 歌词显示行数 |
| `lyricsEnabled` | `bool` | `true` | 显示歌词 |
| `accentColor` | `String` | `''` | 自定义主题色（`#rrggbb`，空表示默认） |
| `expSpeedSlider` | `bool` | `false` | 实验：倍速滑块 |
| `speedMin` | `double` | `0.25` | 倍速滑块最小值 |
| `speedMax` | `double` | `4` | 倍速滑块最大值 |
| `expLyricsFill` | `bool` | `false` | 实验：歌词逐字渐变填充 |
| `expAutoLyrics` | `bool` | `false` | 实验：自动寻找缺失歌词 |
| `natQuiet` | `bool` | `false` | 国庆彩蛋：临时切回默认深浅主题 |

### 4.4 枚举

`PlayMode`（对应桌面版 `MODES`）：

| 枚举值 | `id` | 中文名 | Font Awesome 图标 |
| --- | --- | --- | --- |
| `off` | `off` | 无 | `ban` |
| `one` | `one` | 单曲循环 | `repeat` |
| `all` | `all` | 列表循环 | `arrowsRotate` |
| `sequence` | `sequence` | 顺序播放 | `arrowRightLong` |
| `shuffleSmart` | `shuffle_smart` | 随机播放(智能) | `wandSparkles` |
| `shuffle` | `shuffle` | 随机播放 | `shuffle` |

- `ImgFit { contain, actual, fill }`
- `VidFit { contain, cover, fill }`

### 4.5 设置的序列化与兼容

- `toJson()` 输出全部字段；`playMode` 存 `id`，`imgFit` / `vidFit` 存 `enum.name`。
- `fromJson(raw)` 含**旧版本迁移**：若 `raw['playMode'] == null`，则按旧的 `shuffle` / `loopMode` 字段推断 `playMode`（`shuffle:true` → `shuffle`；`loopMode` 为 `one`/`all`/`off` → 对应值），与桌面版 `loadSettings` 一致。
- 所有字段读取均带类型与默认值兜底，非法值一律回退默认。
- `SettingsStore` 固定使用 key `sylph:settings`，解析失败时返回 `AppSettings()` 默认值。
- 颜色工具：`lightenHex(hex, amt)`（把 `#rrggbb` 混入白色变浅）、`parseHexColor(hex)`（解析为 `Color`）。

---

## 五、目录与模块结构

```text
mobile/
├── pubspec.yaml
├── assets/
│   └── icon.png
└── lib/
    ├── main.dart              # 入口：后台播放初始化 / 音频会话 / Provider 注入
    ├── state/
    │   ├── app_state.dart     # AppState（全局状态与业务逻辑，约 1028 行）
    │   └── playback.dart      # MediaHandle / AudioHandle / VideoHandle / FadeCtl
    ├── models/
    │   ├── app_settings.dart  # AppSettings / 枚举 / SettingsStore / 颜色工具
    │   └── media_item.dart    # MediaType / MediaExt / MediaItem / TypeMeta / 工具函数
    ├── ui/
    │   ├── app_shell.dart     # 主骨架：顶栏 / 主舞台 / 控制条 / 队列覆盖层 / 提示层
    │   ├── audio_view.dart    # 音乐视图：封面 / 频谱 / 标题 / 歌词
    │   ├── video_view.dart    # 视频视图：画面 / 滤镜 / 手势
    │   ├── image_view.dart    # 图片视图：缩放平移 / 旋转 / 鹰眼图
    │   ├── settings_page.dart # 设置页（5 个 tab）
    │   ├── queue_panel.dart   # 队列面板：列表 / 网格 / 搜索 / 筛选 / 缩略图
    │   └── info_modal.dart    # 文件信息弹窗
    ├── logic/
    │   ├── lrc.dart           # LRC 解析 / 分组 / 逐字填充模型
    │   ├── auto_lyrics.dart   # LRCLIB 联网查找 / sidecar 本地歌词 / 清洗
    │   ├── media_probe.dart   # 媒体类型内容嗅探（Android 平台通道）
    │   ├── video_thumb.dart   # 视频抽帧缩略图（Android 平台通道）
    │   └── visualizer.dart    # 音频频谱（Android 平台通道）
    └── theme/
        └── app_theme.dart     # SylphColors / resolveColors / SylphColorsScope
```

各模块职责：

- **state**：集中式状态与业务逻辑。`app_state.dart` 承载队列、播放、歌词、图片查看器、设置持久化等全部业务；`playback.dart` 只负责播放器句柄与音量渐变的底层封装。
- **models**：纯数据模型、枚举、序列化与格式化工具，不依赖 UI。
- **ui**：页面与视图组件，全部通过 `provider` 读写 `AppState`，配色通过 `SylphColorsScope.of(context)` 获取。
- **logic**：与平台或外部资源交互的算法与通道服务。
- **theme**：配色定义、解析与向下传递的 `InheritedWidget`。

---

## 六、三个播放句柄 / 媒体封装方式

`lib/state/playback.dart` 定义了统一的媒体控制抽象：

### 6.1 `MediaHandle`（抽象接口）

```dart
abstract class MediaHandle {
  String? get sourceId;      // 当前加载的源（路径或 URL）
  bool get playing;
  double get positionSec;
  double get durationSec;
  bool get hasDuration;
  Future<void> play();
  Future<void> pause();
  Future<void> seekSec(double sec);
  Future<void> setVolume(double v);   // 0~1
  Future<void> setSpeed(double v);
  Future<void> disposeHandle();
}
```

### 6.2 `AudioHandle`（音频，`just_audio`）

- 内部持有 `AudioPlayer player`（公开字段）。
- `load(pathOrUrl, {isUrl, title})`：
  - 本地文件用 `AudioSource.file`，远程用 `AudioSource.uri`。
  - **每个音源必须挂 `MediaItem` 标签**（`id`、`title`、`album: 'Sylphplay'`），`just_audio_background` 靠它填充通知栏 / 锁屏的标题、专辑、封面；缺标签会直接抛异常。
- `seekSec` 把秒转为毫秒并 clamp 到 `[0, 1<<31]`。
- `setVolume` clamp 到 `[0,1]`；`setSpeed` 直接透传。
- 在 `AppState` 中**始终存在单例** `audioHandle`。

### 6.3 `VideoHandle`（视频，`video_player`）

- 内部持有 `VideoPlayerController? _c`，通过 `controller` getter 暴露（UI 需要它渲染 `VideoPlayer`）。
- `load`：远程用 `VideoPlayerController.networkUrl`，本地用 `VideoPlayerController.file`，随后 `initialize()`。
- `playing` / `positionSec` / `durationSec` / `hasDuration` 从 `controller.value` 读取。
- `setSpeed` 映射到 `setPlaybackSpeed`。
- 在 `AppState` 中**按需创建**：每次切到视频会 `disposeHandle()` 旧句柄并新建；`stopAll()` 与离开视频时销毁置空。

### 6.4 图片：无独立句柄

源码中**只有两个 `MediaHandle` 实现**（`AudioHandle` 与 `VideoHandle`）。图片没有句柄，`AppState.media` 在图片时为 `null`。图片的查看状态全部由 `AppState` 的图片查看器字段（`imgZoom` / `imgRot` / `imgFitActive` / `imgLeftPct` / `imgTopPct` / `imgNatW` / `imgNatH` / `stageW` / `stageH`）承载，几何计算全部在 `AppState` 中以真实代码实现（`containScale` / `imgDispW` / `imgDispH` / `imgVz` / `mapGeom` / `setImgViewportFromMap`）。这一点与「三个播放句柄」的表述不同，实际是「两个句柄 + 图片状态」。

### 6.5 `FadeCtl`（音量渐变控制）

对应桌面版 `FadeCtl` / `fadeVol`，用 16ms 定时器把句柄音量在指定时长内线性渐变到目标值：

- `fade(m, target, ms, {onDone})`：先 `stop()` 上一次渐变，从 `_lastVol` 起始，逐帧插值；另设一个 `dur + 60ms` 的兜底 `Timer`，即使帧链被打断也一定落到目标音量。
- `stop()`：中断渐变时**把音量落到它本应的目标值**（关键设计，避免首次播放停在 0 导致「没声音、动一下音量才响」）。
- `setLastVol(v)` / `active`。
- 在 `AppState` 中，起播走 `_playWithFadeIn`（先 `setVolume(0)`，再淡入到 `defaultVolume/100`）；暂停走淡出到 0 后 `pause`；切歌走淡出后再加载新媒体（`_switchFadeActive` / `_switchFadeTarget` 合并快速连点）。
- 重要约束：`just_audio` 的 `play()` 返回的 Future 要等暂停 / 播放结束才完成，**绝不能 await**，否则淡入代码永不执行。

---

## 七、主题系统（`lib/theme/app_theme.dart`）

### 7.1 `SylphColors` 设计令牌

一套主题由 12 个颜色组成，对应桌面版 `styles.css` 的 `:root[data-theme]` 变量：

| 令牌 | 深色（dark） | 浅色（light） | 用途 |
| --- | --- | --- | --- |
| `bg` | `#17120C` | `#FBF4EA` | 背景 |
| `bgElev` | `#221911` | `#FFF6EA` | 抬升背景（顶栏 / 控制条） |
| `bgPanel` | `#1D150C` | `#FFF4E3` | 面板背景 |
| `surface` | `#2A1F13` | `#FFE9CF` | 表面 |
| `surface2` | `#35281A` | `#FFDCA8` | 次级表面（选中态） |
| `border` | `#3A2C1B` | `#ECD5B6` | 边框 |
| `text` | `#F4E8D8` | `#3A2612` | 主文本 |
| `textDim` | `#B8A48C` | `#7C5F3F` | 次要文本 |
| `textFaint` | `#7D6B55` | `#B3966E` | 弱文本 |
| `accent` | `#FF7A00` | `#FF7A00` | 主强调色（橙色） |
| `accent2` | `#FF9A3D` | `#FF9A3D` | 次强调色 |
| `accentInk` | `#FFFFFF` | `#FFFFFF` | 强调色上的文字色 |

国庆彩蛋专用色：`nationalRed = #E2231A`、`nationalGold = #FFD700`。

设计语言特征：深色为**暖调深棕 + 橙色强调**，浅色为**奶油米色 + 同款橙色强调**；`accent` 两套主题一致，保证品牌色稳定。

### 7.2 主题计算（`resolveColors`）

```text
dark = (settings.theme == 'dark') || (settings.theme != 'light' && systemDark)
c = dark ? SylphColors.dark : SylphColors.light
if (nationalActive && !settings.natQuiet):
    return c.withAccent(nationalRed, nationalGold)          # 国庆红金
if parseHexColor(settings.accentColor) != null:
    return c.withAccent(custom, lightenHex(custom, 40))     # 自定义主题色
return c
```

- `withAccent` 只替换 `accent` / `accent2`，其余令牌保持不变。
- 自定义主题色的 `accent2` 由 `lightenHex(custom, 40)` 生成（混入白色变浅 40）。

### 7.3 应用到 Material（`toThemeData`）与传递（`SylphColorsScope`）

- `toThemeData()` 依据 `bg.computeLuminance() < 0.5` 判定明暗，`useMaterial3: true`；设置 `scaffoldBackgroundColor` / `canvasColor` 为 `bg`；禁用 splash 与高亮；`colorScheme` 映射 `primary=accent`、`secondary=accent2`、`surface=bgElev`、`onSurface=text`；设置 `dividerColor`、`iconTheme` 与 `sliderTheme`（轨道 / 滑块用 accent）。
- `SylphColorsScope` 是 `InheritedWidget`，`SylphColorsScope.of(context)` 便捷取色；取不到时回退 `SylphColors.dark`。
- `MaterialApp.builder` 与 `AppShell` 都包裹了一层 `SylphColorsScope`，确保 Navigator overlay（弹窗 / 底部弹层）也能正确取色。

---

[返回首页](Home)