# Johell1NS/browser-search

⭐ 563 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Johell1NS/browser-search) · [官网](https://github.com/Johell1NS/browser-search#readme) · 个人维护

**给 AI agent 用的自托管网络搜索与网页阅读技能**

以 skill 形式为支持 skills 的 AI agent 提供联网检索能力：SearXNG 并行查询多个搜索引擎返回结果，Camofox（Firefox 基座）读取多数页面，被拦截的页面由 CloakBrowser（隐身 Chromium）重试，同一调用内自动切换。另支持 PDF、RSS/Atom、站点地图、JSON/CSV 的读取与图片保存。完全本地运行、无需 API key，依赖 Docker 与 Node.js（约 5 GB 磁盘）。不支持社交媒体、付费墙与登录页面。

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

- SearXNG 聚合多搜索引擎结果，多引擎共同命中的结果被标记
- Camofox 读取失败时同调用内自动改用 CloakBrowser 重试
- 支持 PDF、RSS/Atom、sitemap、JSON、CSV 与图片保存
- 页面读取失败以 ok:false 与原因返回，避免误当正文

## 适用场景

- 让 agent 搜索网络并引用来源回答问题
- 读取反爬虫拦截的网页内容
- 作为 deep research 流程中的检索与抓取工具

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Let your AI agent search the web and read the pages it finds, including many that block bots.
> L13:  Works with OpenCode, Claude Code, Cursor, GitHub Copilot, OpenClaw and other agents that support skills.

## 星数曲线

```mermaid
xychart-beta
    title "Johell1NS/browser-search 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 554 --> 564
    line [555, 556, 557, 556, 557, 558, 559, 558, 559, 560, 561, 563, 562, 563, 563]
```

2026-12-04 555 → 2027-01-02 563（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `28081f20894f` · [字段定义](../../DATASET.md)*
