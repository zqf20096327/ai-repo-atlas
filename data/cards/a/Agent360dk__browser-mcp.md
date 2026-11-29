# Agent360dk/browser-mcp

⭐ 68 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Agent360dk/browser-mcp) · [官网](https://browsermcp.dev) · 个人维护

**让 AI 客户端操控你已登录 Chrome 的 MCP 服务器**

一个 MCP 服务器加 Chrome 扩展的组合：让 Claude Code、Cursor、VS Code agent 模式等支持本地 MCP 服务器的客户端控制用户实际登录的 Chrome，沿用现有 cookies 与会话，因此在验证码、2FA 和反爬站点上可继续操作。提供 41 个工具，包括任务中途向用户提问的 browser_ask_user、reCAPTCHA v2 复选框自动点击、打开 Gmail 读取验证码完成登录等流程。多 agent 各占独立配色标签组，最多 20 个并发。MIT 许可，本地运行，无账号与遥测。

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

- 41 个浏览器工具，驱动用户已登录的真实 Chrome
- browser_ask_user 支持任务中途暂停向用户提问（2FA/验证码/凭据输入）
- 最多 20 个并发 agent，各自独立配色标签组
- 严格 CSP、跨域 iframe、shadow DOM 页面下的操作能力测试门禁

## 适用场景

- 操作没有 API 的内部仪表盘、后台管理面板等已登录站点
- 以真实用户流程对自己的 Web 应用做端到端 QA
- 让 agent 遇到 2FA 或敏感步骤时暂停征求用户确认后继续

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L35: Agent360 Browser MCP gives Claude Code (and MCP clients that run local servers, such as Cursor and VS Code agent mo
> L56: claude mcp add --scope user browser-mcp -- npx @agent360/browser-mcp@latest

## 星数曲线

```mermaid
xychart-beta
    title "Agent360dk/browser-mcp 星数(近 13 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-29"]
    y-axis "stars" 58 --> 69
    line [59, 60, 61, 59, 62, 63, 62, 64, 65, 66, 67, 68, 68]
```

2026-10-27 59 → 2026-11-29 68（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `13b01175f614` · [字段定义](../../DATASET.md)*
