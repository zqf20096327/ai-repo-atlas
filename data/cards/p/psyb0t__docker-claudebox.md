# psyb0t/docker-claudebox

⭐ 24 · Shell · WTFPL · 推送 2026-12-18 · [GitHub](https://github.com/psyb0t/docker-claudebox) · [官网](https://ciprian.51k.eu/docker-claude-code-your-ai-dev-agent-containerized-and-unhinged/) · 个人维护

**在 Docker 中运行 Claude Code 并提供 HTTP/MCP/Telegram 等接口的封装**

基于共享的 aicodebox 运行时构建的 Docker 镜像与安装脚本（claudebox 命令），让 Claude Code 可从交互终端、单次脚本、HTTP API、MCP、Telegram 机器人或 cron 定时任务调用。封装器挂载当前目录、持久化 Claude 状态与 SSH 密钥并默认恢复上次会话；提供 minimal 与 full 两种镜像变体。README 明确声明其标准封装并非安全沙箱：使用宿主网络、挂载 Docker socket、给 Claude 免密 sudo 并跳过权限提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | WTFPL |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种调用接口：终端、程序化单次、HTTP API（含 OpenAI 兼容端点）、MCP server、Telegram、cron
- minimal 与 full（含 Go/Python/Node/C-C++/数据库客户端等工具链）两种镜像变体
- 默认挂载当前目录、持久化会话状态并自动恢复上次会话
- 提供 GitHub Action 一次性任务与面向 Codex/OpenClaw 的技能插件

## 适用场景

- 在脚本或 CI 中以 JSON/NDJSON 输出格式调用 Claude Code
- 通过 MCP server 让其他 agent 调用 Claude Code 工具
- 用 Telegram 或 cron 远程/定时运行编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Run Claude Code in Docker, from an interactive terminal, a script, an HTTP client, MCP, Telegram, or a cron schedule
> L72: |HTTP `/run`, files, async polling, and OpenAI-compatible chat|API mode|
> L73: |Streamable HTTP tools for other agents|MCP mode|

## 星数曲线

```mermaid
xychart-beta
    title "psyb0t/docker-claudebox 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-23 24 → 2026-12-22 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `89545f52c175` · [字段定义](../../DATASET.md)*
