# Microck/discord.py-self-mcp

⭐ 88 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Microck/discord.py-self-mcp) · [官网](https://www.npmjs.com/package/discord-selfbot-mcp) · 个人维护

**让 AI 助手以本人身份操作 Discord 账号的 MCP 服务器**

基于 discord.py-self 的本地 MCP 服务器（stdio 默认，可切 Streamable HTTP），把 Claude Code、OpenCode、Codex 等 MCP 客户端桥接到用户个人 Discord 账号，以 selfbot 形式运行。提供约 80 个工具，覆盖消息收发、DM 管理、语音频道、好友关系、角色权限、邀请、线程、服务器文件夹与发现等。附交互式 setup 向导，可经 Playwright 提取 token 并生成客户端配置。README 注明自动化用户账号违反 Discord ToS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 80 个工具覆盖消息/DM/语音/成员/角色/权限/邀请/线程等类别
- setup 向导可经浏览器会话提取 token 并写入客户端配置
- 支持 stdio 与 Streamable HTTP 两种传输方式
- npm 包为 Node.js 封装，底层为 Python 实现

## 适用场景

- 让 AI 助手代为读取和回复我的 Discord 私信
- 用自然语言管理我的服务器角色与频道权限
- 批量整理服务器文件夹和列表布局

## 场景标签

 · 领域:即时通讯/AI 工具接入

## 证据(README 行号)

> L16: this is a local mcp server (stdio transport). your mcp client spawns it as a process, and you provide secrets (like
> L28: discord-py-self-mcp acts as a bridge between your ai assistant (Claude Code, OpenCode, Codex, etc) and your persona
> L30: built on the discord.py-self library by dolfies.

## 星数曲线

```mermaid
xychart-beta
    title "Microck/discord.py-self-mcp 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 79 --> 89
    line [80, 81, 82, 83, 84, 85, 86, 87, 88, 88]
```

2026-12-02 80 → 2026-12-31 88（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7eecb361c426` · [字段定义](../../DATASET.md)*
