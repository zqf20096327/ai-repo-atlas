# romek-rozen/pi-crawl4ai

⭐ 10 · TypeScript · MIT · 推送 2026-09-29 · [GitHub](https://github.com/romek-rozen/pi-crawl4ai) · [官网](https://www.npmjs.com/package/pi-crawl4ai) · 个人维护

**给 pi 编码 agent 提供面向 LLM 的网页抓取与结构化抽取工具**

以 pi 包形式发布的扩展，将 Crawl4AI 与可选的 Trafilatura 抽取接入 pi 会话：注册 crawl4ai 工具、4 个斜杠命令和 3 个子 agent，输出紧凑 Markdown/text/JSON 以降低 token 消耗。支持 BFS/DFS/best-first 深度爬取、BM25 相关性过滤、图片 alt 与 GFM 表格保留。Crawl4AI 与 Trafilatura 安装在隔离 Python venv 中；JSON LLM 抽取需在 Crawl4AI 中另行配置 LLM provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- crawl4ai 工具 + 4 个斜杠命令 + 3 个子 agent（scrape/crawl/extract）
- Trafilatura 本地抽取与 BM25 过滤，README 实测 token 降低最高 88.5%
- 隔离 Python venv 安装，避免 lxml 版本冲突
- 深度爬取支持 BFS/DFS/best-first 与 max_pages 限制

## 适用场景

- 在 pi 会话中抓取文档页面转为紧凑 Markdown 供 LLM 阅读
- 从商品页抽取结构化 JSON（CSS/XPath schema 或 LLM 抽取）
- 并行子 agent 抓取多个站点并链式抽取字段

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: A production-ready pi package that integrates Crawl4AI with optional Trafilatura extraction for compact, token-effic
> L59: The `crawl4ai` tool is available to the LLM in any pi session. Just ask:
> L128: |`/crawl4ai-install [scope]`|Install/update isolated Crawl4AI (>=0.9.4) + Trafilatura (>=2.2.0) venvs; choose `pro

## 星数曲线

```mermaid
xychart-beta
    title "romek-rozen/pi-crawl4ai 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `df474305389d` · [字段定义](../../DATASET.md)*
