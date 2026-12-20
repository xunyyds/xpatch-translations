# XPatch Translations

XPatch Manager 的界面文案翻译仓库。代码与构建在 [xpatch-manager](https://github.com/xunyyds/xpatch-manager)，本仓库只收翻译贡献。

## 目录

- `app/values/strings.xml`：中文源语言，新增 key 先写这里。
- `app/values-en/strings.xml`：英文译文。
- 其他语言放标准 Android 目录，如 `values-zh-rTW`、`values-ja`、`values-ru`、`values-in`。

## 贡献

- 只改目标语言的 `strings.xml`，不改代码，不改 `values/` 源语言文件。
- 保留占位符（`%1$s`、`%2$d`）、XML 标签、转义字符；不要重排 key 或整文件格式化。
- 缺失译文允许留空，会从中文源回退。
- 一个 PR 聚焦一种语言或一个明确范围，附界面截图更佳。

提交后 CI 会自动检查 XML 可解析、key 子集、占位符一致与目录命名。