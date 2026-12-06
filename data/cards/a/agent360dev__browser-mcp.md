# agent360dev/browser-mcp

⭐ 69 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/agent360dev/browser-mcp) · [官网](https://browsermcp.dev) · 个人维护

**让 AI agent 控制你已登录的 Chrome 的 MCP 浏览器工具**

通过 Chrome 扩展加本地 MCP 服务器的组合，让 Claude Code、Cursor 等可运行本地服务器的 MCP 客户端驱动用户已登录的真实 Chrome，沿用现有 cookies 与会话。提供 41 个工具，含 browser_ask_user 人在环节点：遇到 2FA、CAPTCHA 或敏感操作时在屏幕上向用户提问后继续。最多支持 20 个并发 agent，各自使用配色标签组。MIT 许可，本地运行，无账号与遥测；后台标签页的鼠标键盘事件受 Chrome 机制限制。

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

- browser_ask_user 人在环：2FA/CAPTCHA/敏感操作时暂停询问用户
- 复用用户已登录的 Chrome 会话，无需额外登录或 API key
- 41 个工具，支持 20 个并发 agent 与配色标签组隔离
- 自动点击 reCAPTCHA v2 复选框，其余留人工回退

## 适用场景

- 操作没有 API 的内部后台、管理面板或门户站点
- 端到端 QA 测试自己的 Web 应用注册/登录流程
- 让 agent 读取 Gmail 验证码并自动完成登录
- 抓取已登录的分析看板数据并整理成表格

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L35: Agent360 Browser MCP gives Claude Code (and MCP clients that run local servers, such as Cursor and VS Code agent mo
> L39: 41 tools. Auto-clicks the reCAPTCHA v2 checkbox, with a human fallback for the rest. Multi-session color-coded tab 

## 星数曲线

```mermaid
xychart-beta
    title "agent360dev/browser-mcp 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-06"]
    y-axis "stars" 67 --> 70
    line [68, 69, 69]
```

2026-11-30 68 → 2026-12-06 69（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5866a6cd8a55` · [字段定义](../../DATASET.md)*
