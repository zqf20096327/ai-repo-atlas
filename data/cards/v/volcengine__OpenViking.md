# volcengine/OpenViking

⭐ 44,366 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/volcengine/OpenViking) · [官网](https://openviking.ai) · 组织维护 · 中文 README

**AI Agent 的上下文数据库：统一存储记忆、知识与技能**

OpenViking 将 Agent 的知识、记忆与技能组织为 `viking://` 虚拟文件系统，Agent 可用 ls/read/grep 等方式浏览，每个目录带 L0 摘要与 L1 概览，支持按子树做语义检索。会话提交后可抽取为可编辑的 Markdown 记忆，VikingBot 支持编译为 wiki/知识图谱。服务端以 uv/Python 3.10+ 部署，需配置嵌入模型与 VLM 的模型提供方；另提供 CLI、Python/Go/TypeScript SDK、桌面应用、插件安装器及 Volcengine/BytePlus 托管服务。开源服务端采用 AGPLv3。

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

- 知识、记忆、技能统一为带 viking:// URI 的虚拟文件系统
- L0/L1/L2 三层上下文：先读摘要再读全文
- 会话提交抽取为可检查、可编辑、可合并的 Markdown 记忆
- 插件安装器覆盖 Claude Code、Codex、Cursor 等多个编码 Agent

## 适用场景

- 为编码 Agent 提供跨会话的记忆与上下文延续
- 把项目文档、仓库、网页导入为可检索的知识库
- 团队聊天中接入 SuperAgent 让本地 Agent 参与协作
- 自托管服务端管理多用户隔离与资源 ACL

## 场景标签

`Agent 记忆` `向量数据库` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L7: ### The Context Database for AI Agents
> L31: OpenViking is an open-source context database for AI agents — one filesystem for everything an agent knows: knowled
> L139: Connect your coding agent to OpenViking for cross-session context. The OpenViking plugin installer covers Claude C

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/OpenViking 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 43017 --> 44461
    line [43137, 43179, 43217, 43237, 43270, 43338, 43449, 43524, 43568, 43594, 43630, 43679, 43723, 43800, 43839, 43859, 43888, 43936, 43967, 44025, 44063, 44099, 44121, 44153, 44308, 44341, 44341]
```

2026-12-03 43,137 → 2027-01-02 44,341（+1,204）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b226468aa858` · [字段定义](../../DATASET.md)*
