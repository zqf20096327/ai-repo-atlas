# Johell1NS/browser-search

⭐ 558 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Johell1NS/browser-search) · [官网](https://github.com/Johell1NS/browser-search#readme) · 个人维护 · 中文 README

**AI agent 的技能：用 SearXNG/Camoufox/CloakBrowser 搜索、浏览并绕过反爬**

面向 AI coding agent 的 SKILL.md 型技能：编排三个自托管工具——SearXNG 元搜索（Docker, :8080）、Camoufox REST API 浏览器（Docker, :9377，含 Readability.js 正文提取）、CloakBrowser（npm, Playwright 系，针对反爬站点）。执行由确定性脚本约束，模型不直接生成命令。站点触发 Cloudflare/Akamai 等挑战时自动从 Camofox 升级到 CloakBrowser。支持 OpenCode、Claude Code、Cursor 等 70+ agent，经 npx skills 安装后需手动 npm install。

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

- SearXNG 搜索 → Camofox 浏览 → CloakBrowser 绕过反爬的三层流程
- 反爬挑战自动检测与升级切换（Cloudflare/Akamai/DataDome/Imperva/PerimeterX/DDoS-Guard）
- Readability.js 正文提取，自称约 70% token 节省；快照约为原始 HTML 的 10%
- 全自托管，无 API key、无速率限制；SKILL.md 为纯文本可编辑

## 适用场景

- 让 Claude Code/Cursor 等 agent 自主联网搜索和浏览网页
- 抓取有 Cloudflare 等反爬保护的页面内容
- 在 Raspberry Pi 等低功耗设备上长期运行 agent 的联网层

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L13: > **A skill for AI agents.** OpenCode, Claude Code, Cursor, OpenClaw and
> L38: 1. **SearXNG** — metasearch engine for the search phase (multi-source, JSON)
> L232: npx skills add Johell1NS/browser-search

## 星数曲线

```mermaid
xychart-beta
    title "Johell1NS/browser-search 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16"]
    y-axis "stars" 546 --> 559
    line [547, 548, 549, 551, 552, 553, 554, 555, 556, 557, 556, 557, 558, 558]
```

2026-11-17 547 → 2026-12-16 558（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `48ed2b17a304` · [字段定义](../../DATASET.md)*
