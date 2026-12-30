# Johell1NS/browser-search

⭐ 563 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Johell1NS/browser-search) · [官网](https://github.com/Johell1NS/browser-search#readme) · 个人维护 · 中文 README

**自托管的 AI agent 联网搜索技能：搜索并读取网页**

以 agent skill 形式安装到支持 skills 的 AI agent（如 Claude Code、Cursor）中的联网检索工具。工作流为 SearXNG（Docker 聚合多搜索引擎）→ Camofox（常驻 Firefox 浏览器读取页面）→ CloakBrowser（仅在页面被拦截时用隐身 Chromium 重试）。还支持读取 PDF、RSS/Atom、sitemap、JSON/CSV。无需 API key，自托管免费，规则写在可编辑的 SKILL.md 中。限制：无法绕过登录墙/付费墙，不支持社交媒体站点，CloakBrowser 停留在 0.6 版本因其 0.7 起需 license key。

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

- SearXNG + Camofox + CloakBrowser 三级管道，被拦截页面自动切换隐身浏览器重试
- 支持读取 PDF、RSS/Atom、sitemap、JSON、CSV 等非 HTML 内容
- 无 API key、自托管，失败时返回 ok:false 与原因而非误当内容
- 以 skill 而非 MCP server 形式提供，规则为可编辑的纯文本 SKILL.md

## 适用场景

- 让编程 agent（Claude Code/Cursor 等）联网搜索并引用来源回答问题
- 读取普通抓取工具无法访问的反爬网页面
- 自托管替代付费搜索/抓取 API，数据不经第三方服务商

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L13:  Works with OpenCode, Claude Code, Cursor, GitHub Copilot, OpenClaw and other agents that support skills.
> L78: question → SearXNG → Camofox → CloakBrowser → answer with sources
> L84: |SearXNG|Finds pages by querying many search engines|Docker, port 8080|

## 星数曲线

```mermaid
xychart-beta
    title "Johell1NS/browser-search 星数(近 14 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 552 --> 564
    line [553, 554, 555, 556, 557, 556, 557, 558, 559, 558, 559, 560, 561, 563]
```

2026-12-01 553 → 2026-12-30 563（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `04ca5722aca8` · [字段定义](../../DATASET.md)*
