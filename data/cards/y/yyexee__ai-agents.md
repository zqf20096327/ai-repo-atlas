# yyexee/ai-agents

⭐ 61 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/yyexee/ai-agents) · [官网](https://yyexee.github.io/ai-agents/) · 个人维护

**面向 RAG 的网页爬取与结构化提取 CLI 工具**

一个网页爬取工具，将任意页面转为适合 RAG 使用的干净 Markdown，支持按 schema 做结构化提取、带并发限制的批量爬取，以及按链接相关性自适应跟进。以 Python 包形式提供，通过 git clone 获取后可直接命令行运行，支持自托管在本地机器，另有 Telegram 群组的免费 beta 渠道，采用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意页面转为适合 RAG 的干净 Markdown
- 按 schema 进行结构化提取
- 带并发限制的批量爬取与自适应链接跟进
- 支持本地自托管运行

## 适用场景

- 为 RAG 知识库批量抓取并清洗网页内容
- 按自定义 schema 从页面提取结构化数据
- 在本地自托管运行爬取任务

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **LLM-ready web crawling and extraction**
> L20: - Any page → clean Markdown suited for RAG
> L30: python -m crawl4ai crawl https://example.com

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/ai-agents 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 8 --> 65
    line [12, 61, 61]
```

2026-12-21 12 → 2026-12-25 61（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `90859df0d57c` · [字段定义](../../DATASET.md)*
