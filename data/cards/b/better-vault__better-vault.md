# better-vault/better-vault

⭐ 170 · TypeScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/better-vault/better-vault) · [官网](https://better-vault.dev) · 组织维护

**开源 NotebookLM 替代品：用自选模型与来源对话并生成学习材料**

本地优先的研究笔记本应用：用户将 PDF、网页、笔记等来源加入 notebook，与来源对话并获得带引文的回答，或在 Studio 中生成报告、闪卡、测验、表格、思维导图、幻灯片、信息图等学习材料，支持导出为 Word、Markdown、Anki CSV、PowerPoint 等格式。模型自选：使用自己的 OpenAI、Anthropic、Google API key，或连接 Ollama/LM Studio 本地模型。数据存储在浏览器 IndexedDB 或桌面端 SQLite 文件中，无需账户与服务器数据库。音频/视频概览不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话回答引用来源段落，支持内置搜索的 Web 模式
- Studio 生成 9 类学习材料，支持多种导出格式
- 自选模型：自带 API key 或 Ollama/LM Studio 本地模型
- 本地优先：数据存于 IndexedDB 或 SQLite，无账户与服务器数据库

## 适用场景

- 将自己的文献资料导入笔记本，进行带引文的问答
- 从学习资料生成闪卡与测验用于复习
- 离线或隐私要求下用本地模型处理个人文档
- 从来源生成幻灯片与报告用于汇报

## 场景标签

`文档问答` `科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: **An open-source, bring-your-own-model alternative to NotebookLM.**
> L25: better-vault is a free, open-source alternative to Google NotebookLM (now Gemini Notebook). It is a research notebo
> L31: **Choose your model** from OpenAI, Anthropic and Google with your own key, or run a local model through Ollama or L

## 星数曲线

```mermaid
xychart-beta
    title "better-vault/better-vault 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 93 --> 177
    line [100, 105, 106, 108, 109, 112, 121, 146, 147, 150, 152, 156, 160, 162, 163, 165, 168, 169, 170, 170]
```

2026-11-18 100 → 2026-12-17 170（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2464483f0435` · [字段定义](../../DATASET.md)*
