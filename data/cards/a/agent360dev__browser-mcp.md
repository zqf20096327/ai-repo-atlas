# agent360dev/browser-mcp

⭐ 75 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/agent360dev/browser-mcp) · [官网](https://browsermcp.dev) · 个人维护

**让 AI agent 操作你已登录的 Chrome 并可中途向你请求 2FA 的 MCP 服务器**

由 Chrome 扩展与 MCP 服务器两部分组成：扩展将用户已登录的真实 Chrome 暴露给 agent，服务器提供 47 个浏览器工具（导航、截图、点击、填表、网络监控等）。核心机制是 human-in-the-loop——agent 遇到 2FA、CAPTCHA 或敏感操作时可暂停并向页面上的用户提问；扩展弹窗提供一键暂停全部 agent。通过 claude mcp add 或客户端配置注册，扩展与服务器 1.35.1 起自动配对。后台非可见标签页的鼠标键盘输入受 Chrome 限制，工具会如实报错。MIT，本地运行，无账号。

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

- 47 个浏览器工具，通过 Chrome Debugger API 支持严格 CSP、跨域 iframe、shadow DOM 页面
- browser_ask_user 工具支持中途请求 2FA/CAPTCHA/凭据输入
- 最多 20 个并发 agent，各用独立颜色标记的标签组
- 扩展与服务器本地运行，无遥测、无账号

## 适用场景

- 让 agent 在我已登录的 Gmail、内部门户、分析后台等无 API 的站点上完成任务
- 自动化流程中遇到 2FA 或 CAPTCHA 时由我人工介入后继续
- 用真实用户浏览器对我自己的产品做端到端注册流程 QA
- 同时跑多个 agent，各自在独立标签组里工作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Your agent in the Chrome you're already signed into. It can stop and ask you for a 2FA code. MIT, runs on your machi
> L20: 2. Register the server. The extension does nothing on its own:

## 星数曲线

```mermaid
xychart-beta
    title "agent360dev/browser-mcp 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 67 --> 76
    line [68, 69, 70, 71, 72, 73, 72, 75, 75]
```

2026-12-02 68 → 2027-01-01 75（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ba186f52e9cb` · [字段定义](../../DATASET.md)*
