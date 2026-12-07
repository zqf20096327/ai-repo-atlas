# squirrelscan/squirrelscan

⭐ 343 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/squirrelscan/squirrelscan) · [官网](https://squirrelscan.com) · 组织维护

**给编程 Agent 用的网站 QA 审计 CLI，覆盖 SEO/性能/安全/可访问性**

开源 CLI 工具，对网站执行 370+ 条规则、22 类别的审计，覆盖 SEO、性能、安全、可访问性与面向 AI Agent 的可读性（llms.txt、AGENTS.md、Markdown 响应等），输出 LLM 优化格式的修复说明供编程 Agent 直接应用。可通过 CLI、云端、托管/本地 MCP 服务器或 API 运行，为 Claude Code、Cursor、Codex、opencode 提供技能与插件；支持多种输出格式（JSON/HTML/Markdown/LLM 等）、增量爬取、断点续爬与云端浏览器渲染（登录后），并区分免费与 Pro/Team 功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 370+ 规则、22 类别审计（SEO/性能/安全/可访问性/Agent Experience）
- MCP 服务器（托管与本地）+ Claude Code/Cursor 技能与插件
- LLM 优化输出格式与可复制修复 prompt
- 单二进制 CLI，零依赖，多输出格式，增量可恢复爬取

## 适用场景

- 让编程 Agent 审计网站并按修复建议自动改代码后复检
- 上线前检查网站 SEO、性能与安全头部
- 审计网站对 AI 爬虫与 Agent 的可读性（llms.txt/AGENTS.md）
- CI 中定期监控链接失效与站点回归

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: squirrelscan is an Open Source cli tool that audits websites for SEO, performance, security, accessibility, agent ex
> L28: - **Built for coding agents** - Skills for Claude Code, Cursor, Codex and any coding agent run the audit, fix and r
> L31: - **Agent experience** - Audit how well AI agents can read, discover and act on your site: llms.txt, AGENTS.md, Mar

## 星数曲线

```mermaid
xychart-beta
    title "squirrelscan/squirrelscan 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 292 --> 347
    line [296, 308, 310, 311, 312, 313, 314, 316, 317, 320, 321, 330, 334, 336, 337, 339, 340, 341, 342, 343, 343]
```

2026-11-07 296 → 2026-12-07 343（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c01a14e10f2e` · [字段定义](../../DATASET.md)*
