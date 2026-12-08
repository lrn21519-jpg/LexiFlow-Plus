# LexiFlow Plus

<div align="center">

## LexiFlow Plus · Android ARM64

**本地英语阅读与词汇学习工具**

[⬇️ 下载 Android APK](https://github.com/lrn21519-jpg/LexiFlow-Plus/releases/download/android16-arm64-latest/app-universal-debug.apk) · [查看全部版本](https://github.com/lrn21519-jpg/LexiFlow-Plus/releases)

Android 16 / ARM64 · Debug 测试版

</div>

> **安装包说明：** 当前提供的是自动构建的 Debug 测试版，尚未完成所有 Android 真机验收。若手机提示安装风险，请先核对来源。若与已安装的原版签名不同，可能需要先卸载旧版；卸载会清除旧版本地数据，请提前备份。

## 功能简介

LexiFlow 是本地英语阅读工具。安装版可导入本机的 TXT、Markdown、EPUB、PDF 或 Word（.docx），点击单词查询 ECDICT，把释义和原文语境放进生词本，再按自己的节奏复习。安装包内含词典和界面资源，首次启动即可离线学习。

[原版项目与历史版本](https://github.com/killsiwk1/LexiFlow-Reader/releases/tag/v1.1.5) · [查看测试报告](docs/测试报告.md)

在「设置 → 外观与阅读」或书中的「阅读排版」切换全局主题。TXT 沿用第一版的单栏文章和底部翻页，PDF 在独立文档视图顶部提供翻页、目录、缩放和搜索。「适合整页」可以一次查看完整的原页。

在首页或书架点「导入文章」，按钮旁列有支持的格式。DOCX 使用独立的 Word 文档视图，保留常见文字样式、段落、列表、表格、内嵌图片和显式分页。含 DOCX 的 JSON 备份请使用 1.1.2 或更新的兼容安装版恢复。

## 下载与安装

1. 点击页面顶部的「下载 Android APK」。
2. 下载完成后，在手机文件管理器中打开 APK。
3. 按 Android 提示允许本次安装并完成安装。
4. 如遇到签名冲突，先备份旧版数据，再卸载旧版后安装测试版。

每次 Android ARM64 构建成功后，GitHub Actions 会自动更新 [最新测试版下载页](https://github.com/lrn21519-jpg/LexiFlow-Plus/releases/tag/android16-arm64-latest)。无需进入 Actions 页面，也无需下载构建日志。

## 项目文档

- [使用说明](docs/使用说明.md)
- [技术架构和目录](docs/技术架构.md)
- [测试报告与已知问题](docs/测试报告.md)
- [词典来源和许可](docs/词典说明.md)

## 从源码运行

需要 Node.js 22 或更高、pnpm 11，以及对应平台的 Tauri 2 编译环境。首次安装开发依赖需要网络。开发前从原版项目 v1.1.5 Release 下载 ECDICT.lexdict，在项目根目录运行 `python3 scripts/unpack_dictionary.py /path/to/ECDICT.lexdict`。脚本校验全部 128 个分片。

```sh
pnpm install --frozen-lockfile
pnpm test
pnpm dev
```

本机开发入口为 `http://127.0.0.1:1420`。浏览器和原生应用各有自己的本地数据库，迁移学习记录请使用 JSON。

```sh
pnpm build
pnpm tauri dev
pnpm tauri build
```

在 Windows 安装 MSVC、Windows SDK、WebView2 和 Rust；在 macOS 安装 Xcode Command Line Tools 和 Rust。跨平台构建和签名情况以测试报告为准。

Android 工程位于 `src-tauri/gen/android`。配置 JDK、Android SDK、NDK、Rust Android 目标及 `ANDROID_HOME`、`NDK_HOME`、`JAVA_HOME` 后执行：

```sh
pnpm tauri android build --apk --split-per-abi --target aarch64 x86_64
```

正式发布 Android 更新需要保留同一签名密钥。项目没有嵌入发布私钥。当前公开下载为测试版，验收范围见 docs/测试报告.md。

## 许可

软件使用 GPL-3.0-only。第三方组件和词典沿用各自的许可。
