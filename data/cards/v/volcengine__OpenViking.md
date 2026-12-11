# volcengine/OpenViking

⭐ 43,449 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/volcengine/OpenViking) · [官网](https://openviking.ai) · 组织维护 · 中文 README

**面向 AI Agent 的上下文数据库：统一记忆、知识与技能**

OpenViking 将 Agent 的知识、记忆与技能组织为 viking:// 虚拟文件系统，Agent 可用 ls/tree/read/write/grep 等文件式操作导航，目录带 L0/L1 摘要与 L2 全文的三层加载结构。会话提交后可抽取记忆为可编辑的 Markdown；检索支持目录子树范围限定与基于会话上下文的检索规划。提供 ov CLI、Python/Go/TypeScript SDK 与 HTTP API，插件安装器覆盖十余种编码 Agent 客户端；服务器可自部署（uv/Python 3.10+，需配备嵌入模型与 VLM 的模型提供方），另有托管服务与商业版。开源版采用 AGPLv3。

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

- viking:// 虚拟文件系统统一存储知识、记忆与技能，支持文件式操作与人工检查编辑
- L0 摘要/L1 概览/L2 全文三层加载机制
- 插件安装器覆盖 Claude Code、Codex、Cursor、GitHub Copilot 等编码 Agent
- 提供 ov CLI、Python/Go/TypeScript SDK、HTTP API 及 Docker 镜像

## 适用场景

- 为编码 Agent 提供跨会话的上下文记忆
- 把项目文档、网页等资料导入后供 Agent 语义检索
- 自托管管理团队共享的 Agent 知识库与技能

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L31: OpenViking is an open-source context database for AI agents — one filesystem for everything an agent knows: knowled
> L139: Connect your coding agent to OpenViking for cross-session context. The OpenViking plugin installer covers Claude C

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/OpenViking 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 41973 --> 43583
    line [42107, 42200, 42232, 42266, 42313, 42376, 42424, 42482, 42536, 42566, 42609, 42663, 42772, 42873, 42940, 42974, 43013, 43078, 43137, 43179, 43217, 43237, 43270, 43338, 43449, 43449]
```

2026-11-12 42,107 → 2026-12-11 43,449（+1,342）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b12d36ad1d47` · [字段定义](../../DATASET.md)*
