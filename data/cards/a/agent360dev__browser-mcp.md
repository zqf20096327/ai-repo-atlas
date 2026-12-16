# agent360dev/browser-mcp

⭐ 71 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/agent360dev/browser-mcp) · [官网](https://browsermcp.dev) · 组织维护

**让 AI agent 控制用户已登录 Chrome 的 MCP 浏览器工具**

MCP 服务器与 Chrome 扩展组合：MCP 客户端（Claude Code、Cursor、VS Code agent 模式等）通过它接管用户已登录的真实 Chrome，操作 cookies、会话与已登录站点，提供 41 个工具（截图、点击、填写、读取验证码、reCAPTCHA 复选框、网络监控、CORS 绕过等），支持最多 20 个 agent 并行并按颜色分组标签页。可在命中登录墙时暂停询问用户（browser_ask_user）再继续，适合无 API 平台操作与端到端 QA。需本地运行，MIT 许可，无账号与遥测；Chrome 限制后台标签页的鼠标键盘事件为已知硬限制。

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

- 41 个浏览器操作工具，本地运行，MIT，无遥测
- 命中 2FA/CAPTCHA 等敏感步骤时暂停并在屏幕上询问用户
- 驱动已登录的真实 Chrome 会话，最多 20 个 agent 各自标签页分组
- 可通过读取 Gmail 验证码完成无 API 平台的登录流程

## 适用场景

- 在无 API 的内部仪表盘、后台管理面板上自动化操作
- 以真实用户会话对我的 Web 应用做端到端 QA
- 让 agent 代我完成已登录站点（如 LinkedIn、Reddit）上的日常任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L35: Agent360 Browser MCP gives Claude Code (and MCP clients that run local servers, such as Cursor and VS Code agent mo
> L39: 41 tools. Auto-clicks the reCAPTCHA v2 checkbox, with a human fallback for the rest. Multi-session color-coded tab 
> L56: claude mcp add --scope user browser-mcp -- npx @agent360/browser-mcp@latest

## 星数曲线

```mermaid
xychart-beta
    title "agent360dev/browser-mcp 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-16"]
    y-axis "stars" 67 --> 72
    line [68, 69, 70, 71, 71]
```

2026-11-30 68 → 2026-12-16 71（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c34d5e79c2d2` · [字段定义](../../DATASET.md)*
