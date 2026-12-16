# squirrelscan/squirrelscan

⭐ 350 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/squirrelscan/squirrelscan) · [官网](https://squirrelscan.com) · 组织维护

**给编码 agent 用的网站 QA 审计 CLI，输出可执行的修复指令**

squirrelscan 是开源 CLI 工具，对网站执行 SEO、性能、安全、可访问性、Agent Experience（AI 爬虫可读性）等 370+ 条规则、22 个类别的审计，报告为每条问题提供可粘贴给编码 agent 的修复提示。可通过 CLI、云端审计、托管或本地 MCP 服务器、API 运行；提供面向 Claude Code、Cursor、Codex、opencode 的 skills 与插件实现「审计-修复-复审」循环。支持单二进制零依赖、多种输出格式（JSON/HTML/Markdown/LLM 等）、增量爬取与断点续爬。登录后提供云浏览器渲染、AI 页面分析、定时审计、链接监控等附加功能。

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

- 370+ 审计规则覆盖 22 个类别（SEO/安全/可访问性/性能等）
- Agent Experience 类别：审计 llms.txt、AGENTS.md、AI 爬虫所获内容等
- MCP 服务器、skills 与 Claude Code/Cursor 插件集成，报告含可复制的修复提示
- 单二进制零依赖 CLI，支持 JSON/HTML/Markdown/LLM 等输出格式与增量爬取

## 适用场景

- 让编码 agent 自动审计网站并按报告修复页面后复审
- 上线前检查 SEO、安全头、可访问性与链接健康
- 评估站点对 AI 爬虫与 agent 的可读可发现程度
- 云端定时监控外链断链与站点回归

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: squirrelscan is an Open Source cli tool that audits websites for SEO, performance, security, accessibility, agent ex
> L28: - **Built for coding agents** - Skills for Claude Code, Cursor, Codex and any coding agent run the audit, fix and r
> L31: - **Agent experience** - Audit how well AI agents can read, discover and act on your site: llms.txt, AGENTS.md, Mar

## 星数曲线

```mermaid
xychart-beta
    title "squirrelscan/squirrelscan 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 310 --> 352
    line [313, 314, 316, 317, 320, 321, 330, 334, 336, 337, 339, 340, 341, 342, 343, 344, 345, 346, 349, 349]
```

2026-11-17 313 → 2026-12-16 349（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `4dcea9cff88f` · [字段定义](../../DATASET.md)*
