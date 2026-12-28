# MaximaLabs/dev-mcp-suite

⭐ 97 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/MaximaLabs/dev-mcp-suite) · [官网](https://maximalabs.tech) · 个人维护

**为 AI 编码代理提供本地持久记忆与会话交接的 MCP 服务器套件**

由四个本地 MCP 服务器组成的套件：project-memory 提供基于 Markdown 的持久项目知识库与本地向量检索，devjournal 记录会话时间线并支持交接/恢复，checkpoint 提供独立于 git 的文件快照回滚，context-pack 提供仓库索引简报、依赖影响分析与预检检查。面向独立开发者，通过 npm 发布，一条 init 命令可自动配置已安装的 MCP 客户端，数据全部存本地、零遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个本地 MCP 服务器：项目记忆、会话交接、独立快照、仓库简报
- 本地 384 维向量检索，可选接入 OpenAI 兼容 embeddings 端点
- 一条 npx init 命令自动配置 Codex CLI、Claude Code、Cursor 等客户端
- 零遥测、纯本地 Markdown/JSON 存储，支持离线隔离运行

## 适用场景

- 会话重启后一键恢复给 AI 代理解释过的项目上下文
- AI 大规模重构前创建独立于 git 的文件快照以便回滚
- 提交前用 pack_audit 检查泄漏的密钥与缺失的 .gitignore
- 为每次任务生成增量索引的仓库简报，避免重复读取项目

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Local-first MCP servers that give coding agents persistent project memory, session handoff/resume, and git-indepen
> L21: **Dev MCP Suite** is four local, zero-telemetry MCP (Model Context Protocol) servers built for solo developers and 
> L55: |🧠 **`project-memory`**|**Obsidian-Grade Knowledge Vault**: Persistent Markdown notes, wiki-links (`[[note]]`), MOC

## 星数曲线

```mermaid
xychart-beta
    title "MaximaLabs/dev-mcp-suite 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-28"]
    y-axis "stars" 95 --> 98
    line [96, 97, 97]
```

2026-11-27 96 → 2026-12-28 97（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `198bedd27e6d` · [字段定义](../../DATASET.md)*
