# volcengine/OpenViking

⭐ 43,800 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/volcengine/OpenViking) · [官网](https://openviking.ai) · 组织维护 · 中文 README

**AI Agent 的上下文数据库：统一记忆、知识 RAG 与技能**

面向 AI Agent 的开源上下文数据库，将知识、记忆与技能组织为 `viking://` 虚拟文件系统，Agent 可用 ls/read/write/grep 等文件操作浏览与检索；目录带 L0 摘要/L1 概览/L2 全文三级加载层，会话可提交为可检查的 Markdown 记忆。服务端需 uv、Python 3.10+ 及提供 embedding 模型与 VLM 的模型供应商，开源版采用 AGPLv3，另有火山引擎/BytePlus 托管版与商业自管版。提供 CLI、Python/Go/TypeScript SDK、HTTP API 与桌面应用。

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

- 以 viking:// 虚拟文件系统统一存储知识、记忆与技能
- L0/L1/L2 三级上下文分层，先读摘要再决定读全文
- 插件安装器覆盖 14+ 编码 Agent（Claude Code、Cursor、Codex 等）
- 提供 Desktop 应用、Docker 镜像与 Python/Go/TypeScript SDK

## 适用场景

- 为编码 Agent 提供跨会话的上下文与记忆存取
- 把项目文档、仓库、网页导入为可语义检索的知识库
- 把会话归档为可检查、可编辑的记忆文件
- 自托管生产级上下文服务并做多用户隔离

## 场景标签

`Agent 记忆` `RAG` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L31: OpenViking is an open-source context database for AI agents — one filesystem for everything an agent knows: knowled
> L139: Connect your coding agent to OpenViking for cross-session context. The OpenViking plugin installer covers Claude C

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/OpenViking 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 42287 --> 43937
    line [42424, 42482, 42536, 42566, 42609, 42663, 42772, 42873, 42940, 42974, 43013, 43078, 43137, 43179, 43217, 43237, 43270, 43338, 43449, 43524, 43568, 43594, 43630, 43679, 43723, 43800]
```

2026-11-19 42,424 → 2026-12-18 43,800（+1,376）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bb0d184d11f2` · [字段定义](../../DATASET.md)*
