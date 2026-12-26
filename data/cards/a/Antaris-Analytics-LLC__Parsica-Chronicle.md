# Antaris-Analytics-LLC/Parsica-Chronicle

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Antaris-Analytics-LLC/Parsica-Chronicle) · [官网](https://parsica.ai/chronicle) · 组织维护

**为 AI 编码/聊天会话提供持久记忆与共享日志的 MCP 服务**

Chronicle 是一个通过 MCP 提供服务的单一小服务：Claude Code、Claude 聊天、ChatGPT 和 Codex 等会话共同读写一份共享日志，记录已完成事项、决策与后续计划，下一会话可从中接续工作，避免上下文耗尽或切换工具带来的损失。功能包括日志、持久记录与排序原因可查的搜索、置顶、公告板、会话对话副本（可关闭）、浏览器页面，以及凭据形态文本的写入拦截。可部署在本机或用户自己的 Fly.io/Render 云账户；默认关闭后台工作时不调用任何模型。当前为 beta 版，访问模型为单一共享 token，面向单人多会话使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 所有会话共享的持久日志：检查点、交接与笔记，且内容不可编辑或删除
- 凭据形态文本（API key/token）被拦截不写入存储
- 可部署在用户自己的 Fly.io 或 Render 账户，数据由用户自己持有
- Claude Code 插件与 hooks 将会话提示与回复发送到服务

## 适用场景

- 在多个 AI 编码会话间保留工作进度与决策记录
- 在 Claude Code、Codex、ChatGPT 等工具之间切换时接续之前的任务
- 在本机或自有云账户中自托管会话记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Durable memory and a shared journal for AI coding and chat sessions, served over MCP.
> L9: Chronicle is one small service that every session reads and writes: Claude Code, Claude chat, ChatGPT
> L49: With the background work off, which is the default, Chronicle calls no model and costs nothing more.

## 星数曲线

```mermaid
xychart-beta
    title "Antaris-Analytics-LLC/Parsica-Chronicle 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-26"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-20 4 → 2026-12-26 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aba8102e59fd` · [字段定义](../../DATASET.md)*
