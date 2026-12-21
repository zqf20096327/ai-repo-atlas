# kurouna/elecxzy

⭐ 23 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/kurouna/elecxzy) · 个人维护 · 中文 README

**Windows 上的 Emacs 键位文本编辑器，内建 MCP 供 AI 操作**

基于 Electron + React + TypeScript 的 Windows 专用文本编辑器，内建 Emacs 键位（kill ring、寄存器、矩形编辑、窗口分割等），不含 Lisp，配置仅用 JSON。AI 相关机制：内建 MCP 服务器，Claude Desktop / Claude Code / Google Antigravity 等 AI 助手可读写缓冲区并操作编辑器；也可从编辑器内调用 AI CLI（claude-cli / antigravity-cli / codex-cli）。同捆 Mozc 与 shunti 两个日文输入引擎、Git/Grep/差分/文件管理器/Markdown 预览与 16 个配色主题。提供 Microsoft Store 版与 NSIS 安装包/zip 版，源代码目前未公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内建 MCP 服务器，AI 助手可读写缓冲区并操作编辑器
- Emacs 键位开箱即用，无 Lisp，仅 JSON 配置（config.json/keybinds.json）
- 同捆 Mozc 与 shunti 独立进程，日文输入与 Emacs 键位不冲突
- 翻译功能经兄弟应用 elecdex 调用 PLaMo 3 Translate，句子不离开本机

## 适用场景

- 在 Windows 上获得无需配置的 Emacs 式编辑体验
- 让 Claude Desktop 等 AI 助手直接读写编辑器缓冲区
- 日文文档编辑：Mozc/shunti 输入、migemo 式检索、Shift_JIS/UTF-16 文件处理
- 编辑器内选定文本直接交给 AI CLI 处理并替换

## 场景标签

 · 领域:编辑器/桌面工具

## 证据(README 行号)

> L17: - **Emacs の操作を、設定なしで。** `C-x C-f`、キルリング、レジスタ、矩形編集、ウィンドウ分割、`winner-mode` など、手に馴染んだ操作がインストール直後から使えます。Lisp は持たず、設定は JS
> L18: - **AI から操作できるエディタ。** MCP サーバーを内蔵し、Claude Desktop / Claude Code / Google Antigravity などの AI アシスタントがバッファを読み書きできます。エデ
> L24: **Windows 専用**です。Microsoft Store 版は自動で更新されます。

## 星数曲线

```mermaid
xychart-beta
    title "kurouna/elecxzy 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-21"]
    y-axis "stars" 21 --> 25
    line [24, 23, 22, 23, 23]
```

2026-11-22 24 → 2026-12-21 23（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6b2e65d2c9e1` · [字段定义](../../DATASET.md)*
