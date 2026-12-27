# nambok/mentedb

⭐ 129 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/nambok/mentedb) · [官网](https://mentedb.com) · 个人维护

**为 AI agent 提供跨轮记忆的 Rust 数据库引擎**

以 Rust 从零实现的存储引擎，为 AI agent 管理跨轮记忆：每轮一次 process_turn 调用，检索与当前消息相关的历史记忆、保存新事实、合并重复并使闲置记忆淡出；事实抽取与用户画像需语言模型（本地插件走已登录的 Claude 账户，自建时配置环境变量），无模型时保存与检索仍可用。提供 Python/TypeScript/Rust 库、REST API、Docker 服务与托管云，嵌入模型可用内置本地模型。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每轮一次 process_turn 调用完成记忆检索、保存与链接
- 事实修正保留历史，支持真实删除并返回回执
- 语义与关键词联合检索，带查询语言
- 按用户与按 agent 隔离记忆，记录每条记忆来源

## 适用场景

- 给 Claude Code、Cursor 等 AI 编码工具接入长期记忆
- 在 Python/TypeScript/Rust 应用中为自建 agent 添加记忆
- 自托管服务为多个应用提供记忆后端

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Memory for AI agents.** MenteDB remembers what was said, finds what matters for the next message, and replaces fac
> L26:   3. process_turn(user_message, reply), which returns `context` for the next turn

## 星数曲线

```mermaid
xychart-beta
    title "nambok/mentedb 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-04", "2026-12-13", "2026-12-18", "2026-12-26", "2026-12-27"]
    y-axis "stars" 124 --> 130
    line [125, 126, 128, 127, 128, 129, 129]
```

2026-11-28 125 → 2026-12-27 129（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3874cb3701e7` · [字段定义](../../DATASET.md)*
