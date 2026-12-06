# axoviq-ai/synthadoc

⭐ 1,960 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**把原始文档编译成可审计本地 wiki 的 LLM 知识引擎**

读取 PDF、表格、网页、音视频等源文档，在摄取时用 LLM 合成为持久化结构化 wiki：自动构建 wikilinks、检测矛盾、标记孤儿页，每条声明带 ^[file:L-L] 行级引用。配套九个对话式维护工作流、5 状态生命周期机、审计日志与成本硬门槛、REST API、MCP server 与 Docker 镜像。输出为本地 Markdown，可在 Obsidian 中浏览编辑，支持个人到企业级部署，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄取时编译知识，每条声明带行级引用与忠实性核查
- 九个对话式维护工作流：矛盾/孤儿/断链修复，diff 预览可回滚
- 不可变 audit.db 审计追踪与软警告/硬门槛成本控制
- 多 LLM 后端：Gemini/Groq/Anthropic/OpenAI/DeepSeek/MiniMax/Qwen/本地 Ollama

## 适用场景

- 把散落的文档攒成可持续维护的团队知识库
- 合规敏感场景下本地自管的审计型知识库
- 用低成本小模型（Haiku/DeepSeek/MiniMax）做个人研究 wiki
- 在 Obsidian 中浏览与编辑自动生成的 wiki

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L43: |**A wiki that maintains itself**|Nine conversational maintenance workflows: contradiction, orphan, broken-citation
> L109: |Provider choice|LLM backends including free-tier Gemini and Groq, paid Anthropic/OpenAI/DeepSeek/MiniMax/Qwen (Da

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 20 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1521 --> 2079
    line [1567, 1957, 1997, 2018, 2031, 2030, 2031, 2032, 2033, 2002, 1999, 2001, 2003, 2002, 2001, 1960, 1958, 1959, 1960, 1960]
```

2026-11-06 1,567 → 2026-12-06 1,960（+393）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d361c4ba239f` · [字段定义](../../DATASET.md)*
