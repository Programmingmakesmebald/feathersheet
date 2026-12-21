# FeatherSheet 0.5.4 简体中文版

基于上游 v0.5.4 的 fork 自用汉化版，仅修改语言资源文件（`src/idiomas/*.json`），未改动任何 Rust 代码。

## 汉化范围

- 界面：菜单、功能区、对话框、右键菜单、设置、状态栏等约 6900 条
- 函数：530 个函数的说明、305 条参数说明、12 个分类、错误码
- 帮助：F1 帮助全文 438 条，含宏指南与宏函数说明
- 函数名保持英文（与中文版 Excel 一致）；品牌名、纸张规格、快捷键等保留原样

## 使用方法

**重要：界面语言需选择 English。** 本版复用 en-US 语言槽位（零代码改动），中文位于 English 字典中。启动后在 设置 → 语言 中选择 English，界面即显示中文。

### Windows

下载 `FeatherSheet-0.5.4-zh-windows-x64.exe`，双击运行（绿色单文件，无需安装）。

### macOS

- Apple Silicon（M 系列）：`FeatherSheet-0.5.4-zh-macos-apple-silicon.dmg`
- Intel：`FeatherSheet-0.5.4-zh-macos-intel.dmg`
- 打开 dmg，将 FeatherSheet.app 拖入应用程序文件夹。
- 与上游一致，未签名未公证：首次打开需右键 → 打开；或执行 `xattr -d com.apple.quarantine /Applications/FeatherSheet.app`。

## 校验

各 `.sha256` 文件可用于校验对应安装包。

## 说明

- 配置目录与官方版共用，语言等设置会共享；建议直接替换官方版使用。
- 未新增「简体中文」语言项；如需语言列表直接显示中文，需修改 Rust 的 `Lingua` 枚举并重编译（后续可选）。
