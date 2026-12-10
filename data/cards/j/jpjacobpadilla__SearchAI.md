# jpjacobpadilla/SearchAI

⭐ 59 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/jpjacobpadilla/SearchAI) · [官网](https://pypi.org/project/search-ai-core) · 个人维护

**为 LLM 提供网页搜索与过滤结果的 Python 库**

Python 库 search-ai-core，提供带高级过滤器的网页搜索：支持按域名、顶级域名、文件类型、地区、关键词、精确短语等 20 余种条件过滤结果。结果可输出为 Markdown 或 JSON 格式，设置 extend=True 时通过 Playwright 加载并提取页面正文与元数据（作者、twitter handle），并支持 Asyncio 异步搜索和代理。出于安全考虑阻止加载 localhost、私有网络及云元数据地址。面向需要在应用中集成搜索能力并喂给 LLM 的开发者。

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

- 20+ 种搜索过滤器（域名/TLD/文件类型/关键词/精确短语等）
- 结果可输出为 Markdown 或 JSON，可附带页面正文内容
- 使用 Playwright 提取页面内容与元数据
- 支持 Asyncio 异步搜索与代理配置

## 适用场景

- 为 RAG 或 LLM 应用抓取适合模型处理的网页内容
- 按域名或文件类型精确定向搜索资料
- 异步批量搜索并提取页面正文

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L1: Search the web with advanced filters and LLM-friendly output formats!
> L24: $ pip install search-ai-core
> L68: To achieve this functionality, SearchAI uses Playwright to load and extract content

## 星数曲线

```mermaid
xychart-beta
    title "jpjacobpadilla/SearchAI 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-10"]
    y-axis "stars" 58 --> 60
    line [59, 59]
```

2026-12-06 59 → 2026-12-10 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `249f6d8e5215` · [字段定义](../../DATASET.md)*
