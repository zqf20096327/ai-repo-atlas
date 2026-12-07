# zulip/zulipmcp

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/zulip/zulipmcp) · 组织维护

**让 AI agent 以 @mention 机器人形式运行在 Zulip 中**

zulipmcp 将 Zulip 的消息读写能力封装为 MCP 服务器：提供读取消息、搜索、回复、监听 @mention 等工具，供 Claude Code、Codex、OpenCode 等 MCP 客户端调用。其 listener 模块监视 @mention 并按 (stream, topic) 生成无头 agent 会话，也可直接以 Python 库形式导入。通过 Zulip 实时事件 API 长轮询实现消息监听，支持以 bot 身份发帖、typing 指示、emoji 表情确认与 dismiss 等会话生命周期控制。依赖 Python 3.10+ 与 Zulip Server 9.0+，需配置 .zuliprc 机器人凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP 服务器形式向任意 MCP 客户端提供 Zulip 读写工具
- listener 监视 @mention 并为每个 stream/topic 生成 agent 会话
- 基于 Zulip 实时事件 API 长轮询监听，避免高频轮询
- 支持 Claude Code、Codex、OpenCode 三种 agent 后端

## 适用场景

- 在 Zulip 频道里 @机器人 让 AI agent 处理任务并回帖
- 将 Zulip 消息读写工具接入自己已有的 MCP 客户端
- 以 Python 库形式在脚本中读取和格式化 Zulip 消息

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L6: Run AI agents in Zulip as @mentionable bots — or wire into any MCP client. Also works as a Python library.
> L63: |`uv run python -m zulipmcp` (or `zulipmcp` after `uv tool install`)|MCP server for Claude Code, Codex, and other M
> L122: The optional `zulipmcp.listener` module watches Zulip for @mentions and spawns one headless agent session per (str

## 星数曲线

```mermaid
xychart-beta
    title "zulip/zulipmcp 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 22 --> 38
    line [23, 26, 28, 29, 31, 32, 33, 34, 36, 37, 37]
```

2026-11-07 23 → 2026-12-07 37（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0493234ad496` · [字段定义](../../DATASET.md)*
