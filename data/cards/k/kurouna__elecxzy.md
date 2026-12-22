# kurouna/elecxzy

⭐ 23 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/kurouna/elecxzy) · 个人维护

**Windows 上 Emacs 键位绑定、可被 AI 通过 MCP 驱动的文本编辑器**

基于 Electron + React + TypeScript 构建的 Emacs 风格文本编辑器，不含 Lisp，配置仅用 JSON。内置 Emacs 默认键位（kill ring、register、矩形编辑、窗口分割等）、增量搜索、跨文件 grep、diff、Git 侧栏、Markdown 预览、PDF/Word/Excel 文本提取，并捆绑 Mozc 与 shunti 两个日语输入引擎及 16 个配色主题。AI 侧：内置 MCP 服务器供 Claude Desktop 等 AI 助手读写缓冲区、调用 AI CLI 命令、以及基于 PLaMo 3 Translate 的本地翻译。仅支持 Windows，通过 Microsoft Store、NSIS 安装包或 zip 分发，源码当前未公开，遵循 MIT 许可。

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

- 内置 MCP 服务器，AI 助手可直接读写缓冲区并操作编辑器
- 捆绑独立版 Mozc 与 shunti 输入引擎，避免 IME 与 Emacs 键位冲突
- 开箱即用：Git、grep、diff、文件管理器、Markdown 预览、16 个主题
- JSON 配置与 TypeScript 插件（隔离 Web Worker 中运行，默认禁用）

## 适用场景

- 在 Windows 上获得无需配置的 Emacs 键位编辑体验
- 让 Claude Desktop 等 AI 助手通过 MCP 直接操作编辑器缓冲区
- 日语场景下的文本编辑与翻译处理

## 场景标签

 · 领域:开发工具/文本编辑器

## 证据(README 行号)

> L17: - **Emacs の操作を、設定なしで。** `C-x C-f`、キルリング、レジスタ、矩形編集、ウィンドウ分割、`winner-mode` など、手に馴染んだ操作がインストール直後から使えます。Lisp は持たず、設定は JS
> L109: - **MCP サーバー**：AI アシスタントが開いているバッファを読み書きし、エディタを操作できます。設定方法は MCP.md をご覧ください

## 星数曲线

```mermaid
xychart-beta
    title "kurouna/elecxzy 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-22"]
    y-axis "stars" 21 --> 25
    line [24, 23, 22, 23, 23]
```

2026-11-23 24 → 2026-12-22 23（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8566e545c8f9` · [字段定义](../../DATASET.md)*
