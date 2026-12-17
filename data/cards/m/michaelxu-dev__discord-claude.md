# michaelxu-dev/discord-claude

⭐ 3 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/michaelxu-dev/discord-claude) · 个人维护

**把 Discord 消息转发给 Claude Code agent 并回传答案的机器人**

基于 Node.js 与 discord.js 的 Discord 机器人，通过 Claude Agent SDK 的 query() 把用户消息交给完整 Claude Code agent 执行，agent 具备读写文件、运行命令、调用 MCP 服务器等工具能力，工作目录由 CLAUDE_CWD 指定。每用户独立会话，60 分钟不活动过期，可用 !claude reset 清空；服务器频道需 !claude 前缀，DM 与白名单频道免前缀。支持 API key 或已登录的 Claude Code CLI 订阅两种鉴权。需注意 agent 默认 bypassPermissions，可无审批执行工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条消息运行完整 Claude Code agent，带文件读写、命令执行、MCP 工具访问
- 按 Discord 用户隔离会话，session_id 续接，60 分钟不活动过期
- API key 与 Claude 订阅登录（USE_CLAUDE_SUBSCRIPTION）双鉴权方式
- 长回复按 Discord 2000 字符上限分行切分，附 typing 指示

## 适用场景

- 在 Discord 里让 Claude Code 读取并总结项目文件
- 通过对话让 agent 直接修改代码、添加脚本
- 挂载自己的 HTTP MCP 服务器扩展 agent 可用工具

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L3: **Talk to Claude Code from Discord. A small bot that relays your messages to a real
> L11: This is not a chat-completion wrapper. Each message runs a full Claude Code agent with
> L26: - **Real agent, real tools**: every prompt goes through `query()` from

## 星数曲线

```mermaid
xychart-beta
    title "michaelxu-dev/discord-claude 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0122988b285f` · [字段定义](../../DATASET.md)*
