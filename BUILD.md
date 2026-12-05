# 构建说明（fork: arthurLKD/huangguo-vip-app）

上游 `0Mayfly/huangguo-vip-app` 的 `build-android.yml` 在当前环境已无法直接构建，本 fork 做了如下修正：

## 1. 工作流
- 触发方式：`workflow_dispatch`（手动）+ `push` 到 `main`。
- **Flutter 固定 3.44.9**（不跟随 `stable` 最新）。原因：Flutter 3.50.x 的 Gradle 插件要求 AGP ≥ 9.1.1，而上游脚手架是 AGP 8.13 / Kotlin 2.1.0，会直接抛
  `DependencyValidationException: Android Gradle Plugin version 8.13.0 is lower than Flutter's minimum supported version of 9.1.1`。
- 产物：`flutter build apk --release --split-per-abi`，上传为 Actions Artifact `Android-Release-APK`
  （`app-arm64-v8a-release.apk` / `app-armeabi-v7a-release.apk` / `app-x86_64-release.apk`）。
- **为什么改 release**：debug 包内置断言，且每次 CI 用随机 debug 签名导致重装必须卸载。release 关闭断言 + 固定自有签名。

## 1.1 启动崩溃修复（2026-12-05）
`lib/main.dart` 原代码：
```dart
colorScheme: ColorScheme.fromSeed(seedColor: Colors.amber),  // 默认 light
brightness: Brightness.dark,                                  // 声明 dark
```
Flutter 3.44.9 在 `theme_data.dart:424` 断言行 `colorScheme!.brightness == brightness` 失败，启动即红屏。
修复：给 `fromSeed` 显式传 `brightness: Brightness.dark`。

## 2. Android 脚手架迁移
旧 Groovy 脚手架（`android/build.gradle` + `settings.gradle` 用 `buildscript{ classpath ... }`）与新 Flutter Gradle 插件不兼容，
表现为 `MainActivity.kt` 编译报 `Unresolved reference 'io'` / `Unresolved reference 'FlutterActivity'`（flutter_embedding 未加入 classpath）。
已按 Flutter 3.44.9 模板迁移为 KTS：

| 文件 | 变更 |
| --- | --- |
| `android/settings.gradle.kts` | 新增，`dev.flutter.flutter-plugin-loader` + AGP **9.0.1** + KGP **2.3.20** 声明，含阿里云镜像 |
| `android/build.gradle.kts` | 新增，仅保留 repos / buildDir 重定向 / clean |
| `android/app/build.gradle.kts` | 新增，`namespace`、Java/Kotlin 目标 JVM_17、release 仍用 debug 签名 |
| `android/gradle.properties` | 重写，`android.newDsl=false`、`android.builtInKotlin=false`、`org.gradle.jvmargs=-Xmx8G` |
| `android/gradle/wrapper/gradle-wrapper.properties` | Gradle **9.1.0**（`-all`） |
| 删除 | `android/build.gradle`、`android/settings.gradle`、`android/app/build.gradle` |

`MainActivity.kt`、`AndroidManifest.xml`、`res/`、`lib/` 未改动。

## 3. 产物校验（[已核验]）
- `package: com.huangguo.huangguo_vip`，`versionName 1.0.0`，`versionCode 2001`
- `minSdk 24`、`targetSdk 36`、`debuggable true`（debug 构建）
- ABI 分包正确：arm64-v8a / armeabi-v7a / x86_64
- sha256（本地解压的 artifact）：
  - arm64-v8a `ea7b892e432a7f3bc5dc0a2274c8efca74514c216b5c558ce1a7fad614f9bae8`
  - armeabi-v7a `4c6afb2fc0ab5b391db6f72d56f6661c14fa15eea9cdeeafebe6d25dec99784c`
  - x86_64 `5e4fa538c36f277cdc5e6c23a82d1c66f56f9c47173bfaf6fc8b1692434ca97d`

## 4. 本地复现命令
```bash
echo "flutter.sdk=$FLUTTER_ROOT" > android/local.properties
flutter pub get
flutter build apk --debug --split-per-abi
# 输出：build/app/outputs/flutter-apk/*.apk
```

## 5. 注意
- 若日后要升级 Flutter 到 3.50+，必须同时把 AGP 提到 ≥ 9.1.1、KGP ≥ 2.4.20、Gradle ≥ 9.3.1。
- release 构建当前用 debug 签名，直接升级安装可能与官方版包名冲突（同包名 `com.huangguo.huangguo_vip`），安装前留意。