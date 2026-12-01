# petertzy/markdown-reader

⭐ 48 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/petertzy/markdown-reader) · [官网](https://petertzy.github.io/markdown-reader/) · 个人维护

**本地优先 Markdown 编辑器：写作/翻译/笔记检索结合 AI 辅助**

基于 Next.js、FastAPI 与 Tauri 的桌面 Markdown 编辑器与阅读器，提供标签页编辑、实时预览、Focus Mode 富文本编辑、文档统计、斜杠命令菜单。AI 部分包括：文档对话、全文/选区翻译、句子对翻译、摘要、格式化、目录生成、代码块清理，AI 修改以 diff 形式供审阅后应用；Notes Context 用本地 SQLite 索引 Markdown 笔记文件夹并检索相关片段供对话使用。支持 BibTeX 引文管理、多格式文档导入与出版导出。功能可用性取决于所选 provider 与可选依赖安装情况。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 辅助写作：对话、翻译、摘要、格式化、目录生成，修改可 diff 审阅
- Notes Context 本地 SQLite 索引检索笔记片段供 AI 对话
- 支持 OpenAI、Anthropic、OpenRouter 及 OpenAI 兼容端点（Ollama、LM Studio）
- BibTeX 引文库、多格式文档导入与出版草稿组装

## 适用场景

- 本地管理 Markdown 笔记与文档并用 AI 辅助写作翻译
- 整文件夹 Markdown 文件批量翻译并逐文件审阅 AI 修改
- 带 BibTeX 引文的学术写作与出版导出
- 接入本地 LM Studio/Ollama 端点离线使用 AI 功能

## 场景标签

`知识库管理` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: Markdown Reader is a desktop Markdown editor and reader built with a Next.js frontend, a local FastAPI backend, and
> L18: - **AI-assisted writing:** Chat about the active document, translate full documents or selections, use sentence-pai
> L22: - **AI providers:** Configure OpenAI, Anthropic, OpenRouter, or OpenAI-compatible endpoints, including local server

## 星数曲线

```mermaid
xychart-beta
    title "petertzy/markdown-reader 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-25", "2026-11-28", "2026-12-01"]
    y-axis "stars" 40 --> 49
    line [42, 41, 44, 45, 46, 47, 48, 48]
```

2026-10-29 42 → 2026-12-01 48（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3bc3cd894736` · [字段定义](../../DATASET.md)*
