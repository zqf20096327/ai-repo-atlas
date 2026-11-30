# heng1234/claude-web

⭐ 96 · HTML · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/heng1234/claude-web) · 个人维护 · 中文 README

**为 Claude Code CLI 提供本地 Web 可视化界面的工作台**

CCW Desk（原 Claude Code Web）为 Claude Code 提供本地 Web 界面：Code 模式通过 Claude Agent SDK 常驻 Node bridge 持有原生持久会话，普通聊天沿用本机 `claude` CLI 路径，前端经 SSE 展示回答流、工具执行、思考状态与文件改动 diff。功能覆盖多会话管理、Git checkpoint 回滚、Token 上下文计量与原生 /compact、MCP 连接器目录、扩展（Skills/Agents/Hooks）安装管理、Chrome MV3 插件与手机端访问码/TOTP 认证。数据默认留在本机，需自备 Claude Code 登录凭据。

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

- Code 模式经 Claude Agent SDK 原生会话运行，支持断线续跑与会话分叉
- Git checkpoint 事务式回滚与文件改动 diff 可视化
- 内置 MCP 连接器目录，支持 stdio 与 http/sse 传输及密钥本机加密
- Chrome MV3 Side Panel 插件与局域网/公网认证访问

## 适用场景

- 在浏览器中可视化管理 Claude Code 会话与工具执行过程
- 多设备（手机/插件）远程访问本机 Claude Code 会话
- 为团队集中管理 Claude Code 的 Skills、MCP 与 Hooks 扩展

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: CCW Desk（原 Claude Code Web）是 Claude Code 的本地 Web 界面。Code 模式使用 Claude Agent SDK 原生持久会话，普通聊天保留 `claude` CLI 路径；两种 run
> L59: - **Agent SDK 原生会话**：Code 模式由一个常驻 Node bridge 持有 Claude Query；每轮只发送本轮消息，沿用原生 Session ID、工具、Hooks、Skills、MCP、自动 comp

## 星数曲线

```mermaid
xychart-beta
    title "heng1234/claude-web 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-30"]
    y-axis "stars" 88 --> 97
    line [90, 91, 92, 89, 93, 94, 95, 96, 96]
```

2026-10-28 90 → 2026-11-30 96（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `55d781f32c19` · [字段定义](../../DATASET.md)*
