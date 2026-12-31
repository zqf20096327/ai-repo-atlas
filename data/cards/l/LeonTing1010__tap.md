# LeonTing1010/tap

⭐ 18 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/LeonTing1010/tap) · [官网](https://taprun.dev/) · 个人维护 · 中文 README

**面向 MCP agent 的本地浏览器自动化：一次 AI 捕获，零 token 确定性重放**

以 MCP 服务器与 CLI 形式提供的浏览器自动化工具：AI 仅在首次捕获时检查页面并编译出确定性的 .flow.json 程序（18 个封闭操作），此后重放为纯数据分发，不再消耗 LLM token。运行于用户真实登录的 Chrome（凭据不离开本机），或以 Playwright 无头模式运行；提供 tap verify 检测页面漂移与失效诊断。通过插件或 npx 接入 Claude Code、Cursor 等 MCP host，另提供 Playwright/Puppeteer/Stagehand 脚本转换适配器。引擎非开源，协议 spec 包公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次捕获编译 .flow.json，重放零 LLM token 且结果确定
- 复用真实 Chrome 登录态，凭据留在本机
- tap verify 检测读步骤漂移并给出变更 diff
- 提供 Playwright/Puppeteer/Stagehand 脚本转 .flow.json 的适配器

## 适用场景

- 让 agent 操作需登录的站点（银行/内部后台/小红书/知乎）
- 定时抓取网站数据而不重复消耗 LLM token
- 将已有 Playwright/Puppeteer 脚本转为可验证的确定性计划
- CI/CD 中以无头浏览器执行数据提取任务

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L21: **Your agent's closed-loop action layer for the browser — the login-gated, exception-heavy, compliance-critical las
> L27: Works with Codex, Claude Code, CodeBuddy, Cursor, Cline, Windsurf and other MCP hosts. Inspect a URL, review the re
> L81: > **Using a coding agent that isn't in that list?** `tap embed` targets are *data, not code*: drop a row into `~/.t

## 星数曲线

```mermaid
xychart-beta
    title "LeonTing1010/tap 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-24", "2026-12-31"]
    y-axis "stars" 17 --> 20
    line [18, 19, 18, 18]
```

2026-12-02 18 → 2026-12-31 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `187720b35840` · [字段定义](../../DATASET.md)*
