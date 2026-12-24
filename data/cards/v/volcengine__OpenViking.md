# volcengine/OpenViking

⭐ 44,025 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/volcengine/OpenViking) · [官网](https://openviking.ai) · 组织维护 · 中文 README

**给 AI Agent 提供统一上下文数据库：合并记忆、知识 RAG 与技能**

OpenViking 将 Agent 的知识、记忆与技能组织为 `viking://` 虚拟文件系统，Agent 可用 ls/tree/read/write/grep 等文件操作导航，目录带 L0 摘要/L1 概览/L2 全文三层加载结构以控制上下文读取量。支持会话归档并将记忆提取为可编辑的 Markdown，语义搜索可限定在子树范围。提供 uv 安装的服务端、ov CLI、Python/Go/TypeScript SDK 与 HTTP API，并通过插件安装器接入 15 种编码 Agent，另有桌面端与 VikingBot 框架。开源版采用 AGPLv3，另有托管 SaaS 与 BYOC 商业版。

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

- 以虚拟文件系统统一知识、记忆、技能，每项带 viking:// URI 可浏览检索
- L0 摘要/L1 概览/L2 全文三层加载，目录摘要先行判断相关性
- 插件安装器覆盖 Claude Code、Codex、Cursor 等 15 种编码 Agent 并自动检测
- DolphinBench 评测中 600 任务通过 475（79.2%）

## 适用场景

- 给我的编码 Agent 加跨会话记忆，让它记住我的偏好
- 把项目文档、代码仓库导入后按子树做语义检索
- 自托管一套带用户隔离与 ACL 的上下文服务

## 场景标签

`Agent 记忆` `RAG` `向量数据库` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L31: OpenViking is an open-source context database for AI agents — one filesystem for everything an agent knows: knowled
> L139: Connect your coding agent to OpenViking for cross-session context. The OpenViking plugin installer covers Claude C
> L258: Run the open-source server in your own environment under AGPLv3. It requires no activation key. Start with server 

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/OpenViking 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 42527 --> 44161
    line [42663, 42772, 42873, 42940, 42974, 43013, 43078, 43137, 43179, 43217, 43237, 43270, 43338, 43449, 43524, 43568, 43594, 43630, 43679, 43723, 43800, 43839, 43859, 43888, 43936, 43967, 44025]
```

2026-11-25 42,663 → 2026-12-24 44,025（+1,362）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ea5dda707feb` · [字段定义](../../DATASET.md)*
