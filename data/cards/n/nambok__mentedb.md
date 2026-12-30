# nambok/mentedb

⭐ 129 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/nambok/mentedb) · [官网](https://mentedb.com) · 个人维护

**为 AI agent 提供持久记忆的 Rust 数据库引擎**

用 Rust 从零构建的存储引擎，为 AI agent 提供跨轮次记忆：每轮调用一次 process_turn，检索相关记忆、保存对话、合并重复事实并让未使用记忆淡出，事实变更时关闭旧事实并保留历史。提供嵌入式库（Python/TypeScript/Rust）、自托管服务器（Docker/Cargo）、托管 API 和 Claude Code 插件等多种运行形态。事实抽取与用户画像需要语言模型；无模型时保存与检索仍可用，Node 包仅按关键词检索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每轮一次 process_turn 调用完成记忆检索、保存与合并
- 本地 candle 模型按语义检索，无需 API key
- 事实修正关闭旧事实并保留历史，支持真实删除并返回回执
- 五种运行形态：嵌入式库、自托管服务器、托管 API、MCP 插件

## 适用场景

- 给 Claude Code、Cursor 等 AI 编码工具加跨会话记忆
- 在自己的 Python/TypeScript/Rust 应用中嵌入 agent 记忆
- 自托管服务器为多个应用统一提供记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Memory for AI agents.** MenteDB remembers what was said, finds what matters for the next message, and replaces fac
> L20: Whichever you pick, memory is one call: `process_turn`.
> L109: Build an agent has the full loop for each language. There are also packages for LangChain and CrewAI.

## 星数曲线

```mermaid
xychart-beta
    title "nambok/mentedb 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-13", "2026-12-18", "2026-12-26", "2026-12-30"]
    y-axis "stars" 125 --> 130
    line [126, 128, 127, 128, 129, 129]
```

2026-12-01 126 → 2026-12-30 129（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `87f232c845ef` · [字段定义](../../DATASET.md)*
