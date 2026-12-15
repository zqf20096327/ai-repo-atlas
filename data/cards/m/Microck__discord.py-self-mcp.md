# Microck/discord.py-self-mcp

⭐ 84 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Microck/discord.py-self-mcp) · [官网](https://www.npmjs.com/package/discord-selfbot-mcp) · 个人维护

**把个人 Discord 账号接入 AI 助手的 MCP 服务器**

基于 discord.py-self 库构建的本地 MCP 服务器，以用户账号（selfbot）身份运行，为 Claude Code、OpenCode、Codex 等 MCP 客户端提供约 70 个工具，覆盖消息收发与搜索、DM 管理、频道与线程操作、语音频道、好友关系、角色与权限管理、邀请、服务器文件夹整理、斜杠命令与模态交互等。默认 stdio 传输，亦支持 Streamable HTTP。README 明确提示：自动化用户账号违反 Discord 服务条款，使用风险自负。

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

- 约 70 个 MCP 工具覆盖消息、DM、频道、角色权限、邀请等账号操作
- 支持斜杠命令、按钮、菜单与模态表单等交互类工具
- 提供 npm wrapper、uv/pip 安装及交互式配置向导（含浏览器提取 token）
- 默认 stdio 本地传输，可选 Streamable HTTP（默认仅监听 localhost）

## 适用场景

- 让 AI 助手代为读取和回复个人 DM 与服务器消息
- 用自然语言整理服务器角色、权限与文件夹布局
- 让 AI 代理点击按钮、提交模态、调用斜杠命令

## 场景标签

 · 领域:AI 生态/工具集成

## 证据(README 行号)

> L16: this is a local mcp server (stdio transport). your mcp client spawns it as a process, and you provide secrets (like
> L28: discord-py-self-mcp acts as a bridge between your ai assistant (Claude Code, OpenCode, Codex, etc) and your persona
> L30: built on the discord.py-self library by dolfies.

## 星数曲线

```mermaid
xychart-beta
    title "Microck/discord.py-self-mcp 星数(近 9 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-22", "2026-11-27", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-15"]
    y-axis "stars" 76 --> 85
    line [77, 78, 79, 80, 81, 82, 83, 84, 84]
```

2026-11-16 77 → 2026-12-15 84（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3e504e4c3e00` · [字段定义](../../DATASET.md)*
