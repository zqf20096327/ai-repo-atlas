# volcengine/OpenViking

⭐ 44,308 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/volcengine/OpenViking) · [官网](https://openviking.ai) · 组织维护 · 中文 README

**给 AI Agent 的上下文数据库：统一记忆、知识 RAG 与技能**

面向 AI Agent 的开源上下文数据库，将知识、记忆与技能组织为 `viking://` 虚拟文件系统，Agent 可用 ls/tree/read/write/grep 等方式浏览与编辑，目录带 L0/L1 分层摘要以便按相关性决定读取深度。部署需 uv、Python 3.10+ 及一个提供嵌入模型和 VLM 的模型供应商；提供 ov CLI、Python/Go/TypeScript SDK、HTTP API 与多编码 Agent 插件安装器。服务端开源代码采用 AGPLv3，另有 Volcengine/BytePlus 托管服务与商业版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 95,297 位贡献者
- 涨星:近 1 天 **+99**(自 20261016 起算)
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 以虚拟文件系统组织知识/记忆/技能，可用文件操作方式浏览与编辑
- L0/L1/L2 三层上下文：先读摘要再决定是否读全文
- 插件安装器覆盖 Claude Code、Codex、Cursor 等多种编码 Agent
- 提供 ov CLI、Python/Go/TypeScript SDK、HTTP API 及 Docker 镜像

## 适用场景

- 为编码 Agent 提供跨会话的长期记忆与上下文回忆
- 把项目文档、代码仓库、网页导入可语义检索的知识库
- 将对话历史提取为可检查、可编辑的 Markdown 记忆文件
- 在团队聊天中接入本地 Agent 共享记忆与知识

## 场景标签

`Agent 记忆` `RAG` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L31: OpenViking is an open-source context database for AI agents — one filesystem for everything an agent knows: knowled
> L45: - **One filesystem for knowledge, memory, and skills.** Resources hold documents and code; memories retain user pre
> L139: Connect your coding agent to OpenViking for cross-session context. The OpenViking plugin installer covers Claude C

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/OpenViking 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 42884 --> 44437
    line [43013, 43078, 43137, 43179, 43217, 43237, 43270, 43338, 43449, 43524, 43568, 43594, 43630, 43679, 43723, 43800, 43839, 43859, 43888, 43936, 43967, 44025, 44063, 44099, 44121, 44153, 44308]
```

2026-12-01 43,013 → 2026-12-31 44,308（+1,295）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c65c5a0448b2` · [字段定义](../../DATASET.md)*
