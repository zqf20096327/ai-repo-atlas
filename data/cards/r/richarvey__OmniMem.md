# richarvey/OmniMem

⭐ 105 · Rust · MIT · 推送 2026-11-24 · [GitHub](https://github.com/richarvey/OmniMem) · [官网](https://omnimem.org) · 个人维护

**给 AI agent 提供跨会话语义记忆的自托管 MCP 服务器**

用 Rust 编写的单二进制记忆服务：为编码 agent 保存情景记忆、项目上下文、RSS 知识、偏好与编译技能五类记忆，经 MCP（streamable HTTP，49 个工具）供任意 agent 查询。内置记忆生命周期、经验评分、死路坟场、矛盾检测、语义去重与信任机制，召回排序综合相似度、时效、经验权重与信任度。嵌入模型（all-MiniLM-L6-v2，ONNX Runtime）本地运行；数据存单个 SQLite 文件。提供 macOS/Windows/Linux 托盘应用与无头服务器（deb/rpm/Docker）两种形态，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种记忆类型统一检索，单 SQLite 文件存储
- Claude Code hooks：会话开场注入简报、拦截重复死路的工具调用
- 召回评分 = similarity × surface_score × recency × experience_weight × date_boost × trust
- 本地嵌入无需 GPU；可选 Anthropic API key 启用 Claude Haiku 抽取/摘要功能

## 适用场景

- 让编码 agent 记住项目决策与失败教训，跨会话复用
- 多台机器/多个 agent 共享同一份记忆
- 把 RSS 阅读内容沉淀为 agent 可检索的知识与技能

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: OmniMem fixes that. It gives your AI agent a memory that lasts across sessions, projects and machines, over MCP, so
> L31: OmniMem 7 is a single binary. The MCP server, the memory engine, the embedding model, RSS ingestion and the databas
> L98: One memory for all of them: claude.ai, Claude Code, Claude Desktop, Cursor, GitHub Copilot, GitLab Duo, AWS Kiro, O

## 星数曲线

```mermaid
xychart-beta
    title "richarvey/OmniMem 星数(近 14 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28"]
    y-axis "stars" 57 --> 109
    line [61, 62, 63, 61, 63, 84, 91, 95, 98, 100, 103, 104, 105, 105]
```

2026-10-26 61 → 2026-11-28 105（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5e8c5d0d112d` · [字段定义](../../DATASET.md)*
