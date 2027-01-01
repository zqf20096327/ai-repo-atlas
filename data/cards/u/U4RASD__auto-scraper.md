# U4RASD/auto-scraper

⭐ 6 · Python · 推送 2026-12-14 · [GitHub](https://github.com/U4RASD/auto-scraper) · 个人维护

**为开发者学习并复用网页抓取策略的智能爬虫**

一个自适应 agentic 网页抓取 CLI：缓存未命中时由强 agent 在 Docker 沙箱内编写并验证 Python 抓取策略，成功后存入 strategies/ 与 memory/；后续运行由轻量 router 只读取 YAML frontmatter 选出候选并执行，失败才升级回强 agent，实现学习成本高、复用近零调用。策略可脱离 LLM 直接运行。面向开发者，定位为概念验证，单机、文件存储，stdout 输出单一 JSON。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 在 Docker 沙箱内生成并验证抓取策略，缓存为可复用 Python 模块
- 双层模型架构：强 agent 学习、moderate router 复用，模型可独立配置
- 已保存策略可零 LLM 调用直接运行
- 内置 AGENTS.md/SKILL.md，可在编码 agent 中驱动运行

## 适用场景

- 对目标网站学习生成抓取策略并在后续批量复用
- 发现同类型同域名页面并批量抽取
- 把爬虫作为工具嵌入编码 agent 工作流

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: An adaptive, agentic web scraper that **learns** how to scrape sites, **caches** working scrapers as reusable Python
> L11: On a cache miss, a **strong agent** fetches the page, searches large responses through an on-disk doc store, writes
> L18: Both call OpenRouter (OpenAI-compatible API), so you can configure `STRONG_MODEL` and `MODERATE_MODEL` independentl

## 星数曲线

```mermaid
xychart-beta
    title "U4RASD/auto-scraper 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-22", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-17 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `46abc98be278` · [字段定义](../../DATASET.md)*
