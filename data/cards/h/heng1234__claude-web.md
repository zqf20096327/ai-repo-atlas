# heng1234/claude-web

⭐ 96 · HTML · Apache-2.0 · 推送 2026-11-22 · [GitHub](https://github.com/heng1234/claude-web) · 个人维护 · 中文 README

**给 Claude Code CLI 提供本地 Web 界面的开发者工作台**

CCW Desk（原 Claude Code Web）为 Claude Code CLI 提供本地 Web 界面，前端经 SSE 展示回答流、工具执行、思考状态与文件改动。Code 模式通过 Claude Agent SDK 与常驻 Node bridge 持有原生持久会话，沿用 Session ID、Hooks、MCP 与自动 compact；普通聊天走 `claude` CLI 路径。支持 Git checkpoint 回滚、断线续跑、MCP 连接器一键目录、局域网/公网访问码认证与 Chrome MV3 插件。需 Python 3.9+ 与 Node.js 18+，依赖本机 Claude Code 登录凭据，无容器沙盒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Code 模式经 Claude Agent SDK 原生持久会话，支持分叉、checkpoint 回退与断线续跑
- Bash/Read/Write/Edit 等工具执行可视化与文件改动 diff 查看
- 内置 MCP 连接器目录（GitHub/Notion/Postgres 等）与密钥本机加密保存
- 手机端访问码/Authenticator 设备认证与 Chrome MV3 Side Panel 插件

## 适用场景

- 在浏览器里管理多个 Claude Code 会话并查看工具执行过程
- 需要回滚 AI 文件改动时用 Git checkpoint 做事务式恢复
- 在手机上通过局域网访问本机 Claude Code 会话
- 为 Claude Code 安装与启停 Skills、Agents、MCP 等扩展

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **Claude Code 的本地可视化工作台。**
> L10: CCW Desk（原 Claude Code Web）是 Claude Code 的本地 Web 界面。Code 模式使用 Claude Agent SDK 原生持久会话，普通聊天保留 `claude` CLI 路径；两种 run

## 星数曲线

```mermaid
xychart-beta
    title "heng1234/claude-web 星数(近 10 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-28"]
    y-axis "stars" 88 --> 97
    line [89, 90, 91, 92, 89, 93, 94, 95, 96, 96]
```

2026-10-26 89 → 2026-11-28 96（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `8f2e2aa08ee5` · [字段定义](../../DATASET.md)*
