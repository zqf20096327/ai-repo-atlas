# Johell1NS/browser-search

⭐ 563 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Johell1NS/browser-search) · [官网](https://github.com/Johell1NS/browser-search#readme) · 个人维护

**让 AI agent 搜索并读取网页的自托管技能，无需 API key**

一个供 AI agent 使用的网页搜索与读取技能，由三个组件组成：SearXNG 聚合多个搜索引擎的查询、Camofox 常驻浏览器读取需渲染的页面、CloakBrowser 以隐身 Chromium 重试被拦截的页面。除 HTML 外还支持 PDF、RSS/Atom、站点地图、JSON/CSV 读取，并支持按关键词提取行、保存图片。以 SKILL.md 形式分发，兼容支持 skills 机制的 agent（OpenCode、Claude Code、Cursor 等）。限制：不绕过付费墙与登录、不支持社交平台、部分严格反爬仍会失败；需要 Docker、Node.js 与约 5GB 磁盘。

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

- SearXNG+Camofox+CloakBrowser 三级页面读取流水线，被拦截页面自动升级重试
- 支持 PDF、RSS/Atom、站点地图、JSON/CSV 等非 HTML 内容读取
- 多引擎聚合搜索并标注多引擎共现结果
- 本地网络保护与下载校验（scripts/audit.sh）

## 适用场景

- 让编码 agent 检索技术文档并给出带引用的回答
- 读取采用 JavaScript 渲染或拦截普通抓取的网页
- 在本地自托管环境下替代付费搜索抓取 API

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Let your AI agent search the web and read the pages it finds, including many that block bots.
> L13:  Works with OpenCode, Claude Code, Cursor, GitHub Copilot, OpenClaw and other agents that support skills.
> L85: |SearXNG|Finds pages by querying many search engines|Docker, port 8080|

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3a4e5de2f683` · [字段定义](../../DATASET.md)*
