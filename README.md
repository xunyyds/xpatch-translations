# XPatch Translations

[XPatch Manager](https://github.com/xunyyds/xpatch-manager) 的官方界面文案翻译（i18n）仓库。代码与构建均在主仓库进行，本仓库仅接收翻译贡献。  
Official UI translation (i18n) repository for [XPatch Manager](https://github.com/xunyyds/xpatch-manager). Source code and builds live in the main repository; this repository accepts translation contributions only.

## 目录结构 / Directory Structure

- `app/values/strings.xml` — 简体中文源语言（由主仓库维护，请勿修改） / Simplified Chinese source strings (maintained upstream; do not edit).
- `app/values-en/strings.xml` — 英文译文 / English translation.
- 其他语言请遵循标准 Android 资源目录命名，如 `values-zh-rTW`、`values-ja`、`values-ru`、`values-in`。 / Other languages follow standard Android resource directory naming (e.g., `values-zh-rTW`, `values-ja`, `values-ru`, `values-in`).

## 贡献指南 / Contributing

- **仅修改目标语言**：只编辑目标语言的 `strings.xml`，不要修改 `app/values/` 源语言文件。
- **保持格式一致**：保留原有占位符（如 `%1$s`、`%2$d`）、XML 标签及转义字符；请勿重排 key 顺序或进行整文件格式化。
- **允许缺省**：尚未翻译的条目可留空或省略，应用会自动回退至中文源文案。
- **PR 规范**：每个 PR 请尽量聚焦于单一语言或明确范围，若能附上实际界面截图更佳。

> 提交 PR 后，CI 会自动校验 XML 语法、key 子集完整性、占位符一致性及目录命名规范。

- **Target language only**: Edit only the target language's `strings.xml`. Do not modify `app/values/`.
- **Preserve formatting**: Keep all placeholders (e.g., `%1$s`, `%2$d`), XML tags, and escape sequences intact. Do not reorder keys or reformat the entire file.
- **Missing strings**: Untranslated entries may be left out and will fall back to the Chinese source text.
- **PR scope**: Keep each Pull Request focused on a single language or a clear scope. UI screenshots are appreciated if available.

> Automated CI checks will validate XML syntax, key subsets, placeholder consistency, and directory naming upon submission.
