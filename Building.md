# 如何编译

本页说明如何从源码构建 Sylphplay：桌面版（Electron）、手机版（Flutter）、Windows 关联助手（assoc-helper），以及 GitHub Actions 自动构建约定与产物命名规则。

---

## 一、环境要求

### 桌面版

| 组件 | 版本要求 | 说明 |
| --- | --- | --- |
| Node.js | **22+** | pnpm 12 要求 Node 22 起 |
| pnpm | **12** | 项目**强制使用 pnpm**，请勿使用 npm / yarn 提交 lock 文件变更 |
| .NET SDK | **net10.0** | 仅 **Windows** 构建 `assoc-helper` 时需要 |
| 目标系统 | Windows 10 / 11、macOS 10.15+、主流 Linux 发行版（x64） | macOS 包必须在 macOS 上构建；Linux 包建议在 Linux / Docker 中构建 |

原生依赖 `sharp`、`@resvg/resvg-js` 会按各平台自动安装对应二进制，无需额外处理。

### 手机版

| 组件 | 版本要求 | 说明 |
| --- | --- | --- |
| Flutter SDK | Dart `>=3.4.0` | 见 `mobile/pubspec.yaml` |
| Java | 17（CI 使用 temurin 17） | Android 构建 |
| Android 工具链 | 无额外要求 | 运行时权限已适配 Android 13+ 的 `READ_MEDIA_*` |
| Xcode | 需 macOS + Xcode | iOS 构建；后台音频已在 `Info.plist` 声明 `UIBackgroundModes: audio` |

### 强制对齐 DLC（可选，仅构建 DLC 时需要）

- Windows x64、Python 3.10+、.NET SDK 10；`whisper small` 模型约 500MB（首次运行自动下载，可缓存）。

---

## 二、桌面版构建

在仓库根目录执行。

### 1. 安装依赖

```bash
pnpm install
```

> 务必使用 pnpm；`pnpm-workspace.yaml` 通过 `allowBuilds` 允许 `electron` 执行安装脚本。

### 2. 启动应用

```bash
pnpm start          # 生产模式启动（等价于 electron .）
pnpm dev            # 开发模式启动（electron . --dev，会打开 DevTools 便于排查）
```

### 3. 构建安装包

产物统一输出到 `dist/`（`electron-builder` 的 `directories.output`）。

```bash
pnpm dist:win       # Windows：NSIS 安装包（等价于 pnpm dist）
pnpm dist:mac       # macOS：dmg
pnpm dist:linux     # Linux：deb
```

各脚本展开说明：

| 命令 | 实际执行 | 产物 |
| --- | --- | --- |
| `pnpm dist:win` | 先 `pnpm build:assoc`（编译 .NET helper），再 `electron-builder --win --publish never` | `dist/Sylphplay-<版本>-Windows-x64-Setup.exe` |
| `pnpm dist:mac` | `electron-builder --mac --publish never` | `dist/Sylphplay-<版本>-macOS-x64-Setup.dmg` |
| `pnpm dist:linux` | `electron-builder --linux --publish never` | `dist/Sylphplay-<版本>-Linux-x64-Setup.deb` |
| `pnpm dist` | 等价于 `pnpm dist:win` | 同 Windows |
| `pnpm build:assoc` | `dotnet publish assoc-helper/assoc-helper.csproj -c Release -o assoc-helper/out -r win-x64` | `assoc-helper/out/assoc-helper.exe` |

> `--publish never` 表示本地构建不会自动发布 Release；Windows 目标通过 `extraResources` 把 `assoc-helper/out` 中的 `assoc-helper.exe` 一并打进安装包。

---

## 三、手机版构建

在 `mobile/` 目录执行。

```bash
cd mobile

flutter pub get                  # 安装依赖
flutter run                      # 调试运行（连接设备 / 模拟器）

flutter build apk --release      # 构建 Android APK
flutter build ios --release --no-codesign   # 构建 iOS（未签名，需 macOS + Xcode）
```

### Android APK 产物路径

```text
mobile/build/app/outputs/flutter-apk/app-release.apk
```

### iOS 未签名 IPA 的手工封装

`flutter build ios --release --no-codesign` 只产出 `.app`，不会直接产出 `.ipa`，需手工封装：

```bash
cd mobile
flutter build ios --release --no-codesign

# 将 Runner.app 放入 Payload/ 目录后整体压缩为 ipa
mkdir -p Payload
cp -R build/ios/iphoneos/Runner.app Payload/
zip -qry "Sylphplay-1.0.0-iOS.ipa" Payload
rm -rf Payload
```

> CI 中的做法与此一致：取 `pubspec.yaml` 的版本号（去掉 `+` 之后的 build 号），生成 `Sylphplay-<版本>-iOS.ipa`。该 IPA 为**未签名**包，安装需自备签名（见 [FAQ](FAQ)）。

### Android 签名说明

`mobile/android/app/build.gradle.kts` 会读取 `android/key.properties`（该文件不入库）：

- 存在时使用其中的 release 签名配置；
- 不存在时**回退到 debug 签名**。

因此没有配置密钥时，`flutter build apk --release` 依然能产出 APK，但使用 debug 签名。

---

## 四、Windows 关联助手（assoc-helper）

- 项目文件：`assoc-helper/assoc-helper.csproj`（`TargetFramework=net10.0`、`RuntimeIdentifier=win-x64`、`SelfContained=true`、`PublishSingleFile=true`，程序集名 `assoc-helper`）。
- 构建命令（已封装为脚本）：

```bash
pnpm build:assoc
# 等价于：
dotnet publish assoc-helper/assoc-helper.csproj -c Release -o assoc-helper/out -r win-x64
```

- 产物：`assoc-helper/out/assoc-helper.exe`（自包含单文件，免依赖）。
- 注意：只有 **Windows** 需要构建它；非 Windows 平台上相关功能不可用。

---

## 五、各平台构建注意事项

### 通用

- **官方源优先**：仓库默认使用官方源（npm 官方仓库 / Electron 官方分发）以保证 CI 构建速度；国内本地开发若嫌慢，可在**用户级** `~/.npmrc` 自行配置镜像，不影响仓库。
- 仓库根目录的 `.gitignore` 已排除 `dist/`、`assoc-helper/out/`、`**/bin/`、`**/obj/`、`mobile/build/`、`mobile/.dart_tool/` 等构建产物。

### Windows

- `pnpm dist:win` 会先编译 .NET helper，需要安装 .NET SDK **10**。
- 生成 NSIS 安装包，支持自选安装目录（`oneClick: false`、`allowToChangeInstallationDirectory: true`）。

### macOS

- **必须在 macOS 上原生构建**：生成 `.icns` / `.dmg` 依赖系统的 `iconutil`、`hdiutil`，需安装 Xcode Command Line Tools。
- 产物**默认未签名**；首次打开会被 Gatekeeper 拦截。正式分发需 Apple 开发者签名与公证。
- macOS 构建**不需要** .NET（CI 的 macOS 工作流未安装 .NET）。

### Linux

- 建议在 Linux（或 Docker）中构建：deb 打包需要 `dpkg`、`fakeroot` 与 `binutils`（`ar`）。
- CI 中额外安装了 `fakeroot binutils xz-utils`（`--no-install-recommends`）。
- Linux 目标只配置了 `deb` 一种格式。

### 原生依赖

- `sharp`、`@resvg/resvg-js` 会按平台自动安装对应二进制，无需额外处理。

---

## 六、GitHub Actions

仓库包含 **5 个工作流**，位于 `.github/workflows/`：

| 工作流文件 | 名称 | 运行环境 | 主要步骤 |
| --- | --- | --- | --- |
| `desktop-windows.yml` | Desktop · Windows | `windows-latest` | Node 22 + pnpm 12 + .NET 10 → `pnpm dist:win` |
| `desktop-macos.yml` | Desktop · macOS | `macos-latest` | Node 22 + pnpm 12 → `pnpm dist:mac` |
| `desktop-linux.yml` | Desktop · Linux | `ubuntu-latest` | 安装 `fakeroot binutils xz-utils` → Node 22 + pnpm 12 → `pnpm dist:linux` |
| `mobile-android.yml` | Mobile · Android | `ubuntu-latest` | Java 17 + Flutter stable → `flutter build apk --release` → 重命名为 `Sylphplay-<版本>-Android.apk` |
| `mobile-ios.yml` | Mobile · iOS | `macos-latest` | Flutter stable → `flutter build ios --release --no-codesign` → 手工封装未签名 IPA |

### 触发方式

所有工作流均配置：

```yaml
on:
  push:
    tags:
      - 'v*'
  workflow_dispatch:
```

即：推送 `v*` 形式的标签（如 `v1.0.0`）时自动构建，也可在 GitHub Actions 页面**手动触发**（workflow_dispatch）。

### 约定

- **权限最小化**：每个工作流设置 `permissions: contents: read`。
- **只上传 artifact，不发布 Release**：各工作流通过 `actions/upload-artifact` 上传产物，且 `if-no-files-found: error`；**没有任何发布 Release 的步骤**。Release 页面的安装包由维护者手动上传发布。
- **安装依赖使用冻结锁文件**：`pnpm install --frozen-lockfile`。
- **pnpm 不启用缓存**：`pnpm/action-setup@v4` 配置 `run_install: false`，且各工作流**未配置 `cache`**，即约定不使用 pnpm 依赖缓存。
- 手机版工作流通过 `defaults.run.working-directory: mobile` 统一在 `mobile/` 目录执行。

### Artifact 名称

| 工作流 | artifact 名称 | 上传路径 |
| --- | --- | --- |
| Desktop · Windows | `sylphplay-windows-x64` | `dist/*.exe` |
| Desktop · macOS | `sylphplay-macos-x64` | `dist/*.dmg` |
| Desktop · Linux | `sylphplay-linux-x64` | `dist/*.deb` |
| Mobile · Android | `sylphplay-android` | `Sylphplay-*-Android.apk` |
| Mobile · iOS | `sylphplay-ios` | `Sylphplay-*-iOS.ipa` |

---

## 七、产物命名规则

桌面版由 `package.json` 的 `build.*.artifactName` 定义；手机版由 CI 脚本按 `pubspec.yaml` 版本号重命名。

| 平台 | artifactName 模板 | v1.0.0 实际产物 |
| --- | --- | --- |
| Windows | `${productName}-${version}-Windows-${arch}-Setup.${ext}` | `Sylphplay-1.0.0-Windows-x64-Setup.exe` |
| macOS | `${productName}-${version}-macOS-${arch}-Setup.${ext}` | `Sylphplay-1.0.0-macOS-x64-Setup.dmg` |
| Linux | `${productName}-${version}-Linux-x64-Setup.${ext}` | `Sylphplay-1.0.0-Linux-x64-Setup.deb` |
| Android | CI：`Sylphplay-${VERSION}-Android.apk` | `Sylphplay-1.0.0-Android.apk` |
| iOS | CI：`Sylphplay-${VERSION}-iOS.ipa` | `Sylphplay-1.0.0-iOS.ipa` |

> 三端桌面配置的 `arch` 均为 `x64`。手机版版本号取自 `pubspec.yaml` 的 `version` 字段并去掉 `+` 之后的 build 号。
>
> 强制对齐 DLC 的分发文件名为 `Sylphplay-AlignDLC-x86_64.zip`（见 `main.js` 的下载地址常量）。需要注意：DLC 下载路径使用的是 `ruanmz/Sylphplay`，与主程序所在的 `RuanMingze/Sylphplay` 是**两个不同的仓库**——这是有意为之，用于把 DLC 的 Release 与主程序的 Release 分开存放，避免两类产物混在同一个 Releases 页面里。因此主仓库的 Release 中不会包含 DLC 压缩包。

---

## 相关页面

- [Architecture](Architecture)：整体结构与各语言职责
- [FAQ](FAQ)：iOS 未签名、Linux 仅 deb 等说明
- [Contributing](Contributing)：提交前的自检要求

---

[返回首页](Home)