# volcengine/OpenViking

⭐ 44,063 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/volcengine/OpenViking) · [官网](https://openviking.ai) · 组织维护 · 中文 README

**为 AI Agent 提供统一上下文数据库，整合记忆、知识与技能**

OpenViking 是面向 AI Agent 的开源上下文数据库，将知识、记忆和技能组织为 `viking://` 虚拟文件系统，Agent 可用 ls/read/grep 等方式浏览检索。目录带自动生成的 L0/L1 摘要分层，Agent 可先读摘要判断相关性再读全文；会话可归档并抽取为可编辑的 Markdown 记忆。服务端需 Python 3.10+ 与 uv，模型侧需配备 embedding 模型与 VLM；提供 Python/Go/TypeScript SDK、HTTP API、CLI、桌面端与官方 Docker 镜像，开源版采用 AGPLv3。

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

- 以虚拟文件系统统一承载 Agent 的知识、记忆与技能，每项带 viking:// URI
- L0 摘要/L1 概览/L2 全文三层加载，Agent 先读摘要判断相关性
- 插件安装器覆盖 Claude Code、Codex、Cursor 等多个编码 Agent，并自动检测本机已装工具
- 提供桌面端应用（macOS/Windows/Linux）与官方 Docker 镜像

## 适用场景

- 为编码 Agent 提供跨会话的记忆与上下文
- 把项目文档、仓库、网页导入为可语义检索的知识库
- 将团队聊天中的讨论沉淀为共享 Agent 记忆
- 自托管部署并做多用户隔离与资源 ACL 管控

## 场景标签

`Agent 记忆` `RAG` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L31: OpenViking is an open-source context database for AI agents — one filesystem for everything an agent knows: knowled
> L46: - **Search a directory, not the whole index.** Scope semantic search to a project or memory subtree instead of scan
> L139: Connect your coding agent to OpenViking for cross-session context. The OpenViking plugin installer covers Claude C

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5a8c69d16759` · [字段定义](../../DATASET.md)*
