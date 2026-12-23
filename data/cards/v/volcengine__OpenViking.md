# volcengine/OpenViking

⭐ 43,967 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/volcengine/OpenViking) · [官网](https://openviking.ai) · 组织维护 · 中文 README

**为 AI Agent 提供统一知识/记忆/技能的上下文数据库**

开源的 Agent 上下文数据库，把知识、记忆与技能统一组织为 viking:// 虚拟文件系统，Agent 通过 ls/read/write/grep 等方式浏览与检索；目录带 L0/L1/L2 三级摘要分层，支持按子树范围的语义检索与会话归档提取记忆。提供 uv 安装的服务端、ov CLI、Python/Go/TypeScript SDK 与 HTTP API，并为 Claude Code、Cursor 等约 20 个编码 Agent 提供插件安装器；另提供桌面应用、Docker 镜像与 VikingBot 框架。开源版 AGPLv3，另有托管 SaaS 与自托管商业版。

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

- 知识/记忆/技能统一为 viking:// 虚拟文件系统，可 ls/read/grep 浏览编辑
- L0 摘要/L1 概览/L2 原文三层上下文加载
- 覆盖 Claude Code、Codex、Cursor 等编码 Agent 的插件安装器
- 提供 Python/Go/TypeScript SDK、HTTP API 与 ov CLI

## 适用场景

- 给编码 Agent 提供跨会话的持久记忆与上下文召回
- 统一管理项目文档、网页等资源的语义检索
- 把 Agent 会话归档为可检查、可编辑的 Markdown 记忆
- 自托管 Agent 记忆服务并做多用户隔离

## 场景标签

`Agent 记忆` `语义搜索` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L31: OpenViking is an open-source context database for AI agents — one filesystem for everything an agent knows: knowled
> L45: - **One filesystem for knowledge, memory, and skills.** Resources hold documents and code; memories retain user pre
> L139: Connect your coding agent to OpenViking for cross-session context. The OpenViking plugin installer covers Claude C

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/OpenViking 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 42474 --> 44102
    line [42609, 42663, 42772, 42873, 42940, 42974, 43013, 43078, 43137, 43179, 43217, 43237, 43270, 43338, 43449, 43524, 43568, 43594, 43630, 43679, 43723, 43800, 43839, 43859, 43888, 43936, 43967]
```

2026-11-24 42,609 → 2026-12-23 43,967（+1,358）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f096ad00aa57` · [字段定义](../../DATASET.md)*
