# PID 控制实验室 · 安卓 APK 打包工程

本压缩包已将你最新编辑的 `pid_control_lab.html` 内置为离线单页应用（位于 `app/src/main/assets/www/index.html`），并配置好了完整的 Android WebView 竖屏沉浸式外壳工程（含震动反馈权限与离线运行支持）。

## 生成 APK 的两种最简方式

### 方式一：免装软件，GitHub 云端一键编译 APK（推荐）
1. 在 GitHub 新建一个仓库（公开或私有均可），将解压后的全部文件上传到仓库根目录（确保 `.github/workflows/build-apk.yml` 一并上传）。
2. 打开仓库顶部的 **Actions** 页面，点击 **Build Android APK** 并运行。
3. 等待约 1~2 分钟编译完成后，在页面底部的 **Artifacts** 区域下载 `PIDControlLab-debug-apk`，解压后即可得到可直接安装到安卓手机的 `app-debug.apk`。

### 方式二：本地 Android Studio 一键打包
1. 解压本压缩包，打开 **Android Studio** -> 选择 **Open** -> 选中解压后的文件夹。
2. 等待 Gradle 自动同步完成。
3. 点击顶部菜单 **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**，完成后即可在 `app/build/outputs/apk/debug/` 目录拿到 `.apk` 安装包。
