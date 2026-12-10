# GoldenLoaf24h/browserpaw

⭐ 44 · TypeScript · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/GoldenLoaf24h/browserpaw) · [官网](https://chromewebstore.google.com/detail/browserpaw/kdghgnagnmhiajodpddfjelnfcdmdkac) · 个人维护 · 中文 README

**让 AI Agent 通过 CLI 控制本机真实 Chrome 会话的桥接工具**

BrowserPaw 由 Chrome 扩展（Chrome Web Store 分发）加本地 CLI 组成：通过 Native Messaging 在本机回环桥接上，为具备 shell 能力的 AI Agent 提供对桌面 Chrome/Chromium 真实会话的命令行控制，复用已登录的 cookies 与扩展，输出 JSON/文本回执与截图、trace 等本地文件。限制包括要求 Node.js 22.6+、支持最多 64 个主机黑白名单、v5 用统一 CLI 取代了旧的 MCP 服务器与 REPL。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Native Messaging 回环桥接复用真实 Chrome 登录态、cookies 与扩展
- 统一 browserpaw CLI 与标准 Agent Skill（SKILL.md），输出紧凑 JSON/文本回执
- 64 主机黑白名单与工具栏即时暂停等本地护栏
- 官方客户端插件覆盖 DeepSeek Harness、Hermes、Claude Code、ChatGPT/Codex 四种宿主

## 适用场景

- 让 AI Agent 操作我日常登录的浏览器完成网页任务
- 为 Agent 提供浏览器控制而不注入大量 MCP schema
- 在本地以允许/阻止列表约束 Agent 可访问的站点

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: BrowserPaw gives any shell-capable AI Agent fast, deterministic command-line control of your everyday desktop Chrom
> L30: The Agent reads the standard BrowserPaw Agent Skill, runs compact `browserpaw` CLI commands over an authenticated l
> L113: All four official client plugins stay synchronized with the canonical `skills/browserpaw/` base skill and v5 CLI. 

## 星数曲线

```mermaid
xychart-beta
    title "GoldenLoaf24h/browserpaw 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-25", "2026-12-09", "2026-12-10"]
    y-axis "stars" 40 --> 45
    line [41, 43, 44, 44]
```

2026-11-11 41 → 2026-12-10 44（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `87881cb0b167` · [字段定义](../../DATASET.md)*
