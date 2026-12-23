# agent360dev/browser-mcp

⭐ 73 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/agent360dev/browser-mcp) · [官网](https://browsermcp.dev) · 个人维护

**让 AI agent 操控你已登录的 Chrome 并可中途向用户询问的 MCP 服务器**

由 Chrome 扩展与 MCP 服务器两部分组成：AI 客户端通过 MCP 协议调用服务器，服务器经扩展驱动用户当前已登录的 Chrome 浏览器，提供 47 个工具（导航、截图、点击、填写、网络监控等）。核心机制是 human-in-the-loop：agent 遇到 2FA 验证码、CAPTCHA 或敏感操作时可暂停并向页面上的用户提问；支持最多 20 个并发 agent，各占独立着色标签组。本地运行、MIT 许可、无账号与遥测。依赖 Chrome 扩展与 MCP 服务器配对（1.35+ 需一次性配对码）。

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

- 提供 47 个浏览器操作工具，经扩展驱动用户已登录的真实 Chrome
- browser_ask_user 支持 2FA/CAPTCHA/敏感操作时中途询问用户
- 支持最多 20 个并发 agent，各自独立着色标签组
- 扩展与服务器无遥测，本地运行，MIT 许可

## 适用场景

- 在无 API 的内部仪表盘或管理面板上自动执行已登录操作
- 让 agent 读取 Gmail 验证码完成登录流程
- 以真实用户浏览器对自己的产品做端到端 QA
- 自动填写表单，敏感步骤前暂停征求确认

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Your agent in the Chrome you're already signed into. It can stop and ask you for a 2FA code. MIT, runs on your machi
> L58: ||Browser MCP|Playwright MCP|BrowserMCP.io (`BrowserMCP/mcp`)|mcp-chrome (`hangwin/mcp-chrome`)|

## 星数曲线

```mermaid
xychart-beta
    title "agent360dev/browser-mcp 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 67 --> 74
    line [68, 69, 70, 71, 72, 73, 73]
```

2026-11-30 68 → 2026-12-23 73（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9c03a1679372` · [字段定义](../../DATASET.md)*
