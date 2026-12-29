# yyexee/crawl4ai

⭐ 153 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/yyexee/crawl4ai) · [官网](https://yyexee.github.io/crawl4ai/) · 个人维护

**为 LLM 与 RAG 提供网页抓取与结构化提取的工具**

通过异步无头浏览器自动化与文档解析，将实时网页转化为供语言模型和 RAG 索引使用的结构化知识：渲染动态脚本与懒加载内容，用启发式过滤去除导航噪声，输出紧凑 Markdown 或经 schema 校验的 JSON。自托管运行，提供 CLI 方式（python -m crawl4ai）执行抓取，并设有 Telegram 群组的免费 beta 渠道。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 异步无头浏览器渲染动态页面与懒加载内容
- 启发式过滤导航杂讯，输出 Markdown 或 schema 校验的 JSON
- CLI 运行方式，自托管在本机执行

## 适用场景

- 为 RAG 索引抓取实时网页内容
- 生成适合嵌入和 agentic 搜索的结构化文档
- 将含动态脚本的页面转为干净的 Markdown

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **LLM-ready web crawling and extraction**
> L18: To supply language models and RAG indexes with structured knowledge from live websites, crawl4ai pairs asynchronous

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/crawl4ai 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 151 --> 154
    line [152, 153, 153]
```

2026-12-26 152 → 2026-12-29 153（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `d898a815cf35` · [字段定义](../../DATASET.md)*
