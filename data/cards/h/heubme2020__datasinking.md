# heubme2020/datasinking

⭐ 25 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/heubme2020/datasinking) · [官网](https://datasink.ing) · 组织维护 · 中文 README

**面向 LLM/RAG/量化的多市场财报全文 Markdown 数据 API 与 MCP 服务**

提供美/中/欧/日/韩/台市场的年报、半年报与季报全文，从各官方披露平台（SEC EDGAR、巨潮资讯、DART、EDINET、MOPS 等）获取并转换为带 YAML frontmatter 的 Markdown，可按股票代码、报告期或章节检索，图表数字可溯源至原始披露。以 REST API、Python 客户端和 8 个工具的 MCP server 形式交付，提供托管与本地两种接入方式；免费密钥每日文档配额 127 份，另有 Plus/Pro 付费档位。仓库本身为示例、教程与研究笔记集合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 MCP 工具接入 Claude/Cursor/Codex 等 AI 客户端
- 官方集成将数据载入 LlamaIndex/LangChain/Haystack
- 支持按章节获取（如仅 MD&A/风险章节）以节省 token
- 覆盖美/中/欧/日/韩/台多市场，每日更新

## 适用场景

- 为财报问答 RAG 系统提供全文语料
- 量化研究中复现财务指标趋势图表
- 让 AI agent 通过 MCP 直接查询公司财报数据

## 场景标签

`RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L6: **Full-text financial reports across the US, Europe and Asia, as clean Markdown.**
> L8: DataSinking serves **full-text financial reports** — annual, semi-annual
> L154: Official integrations load reports straight into **LlamaIndex**, **LangChain**, or **Haystack** — one import, one 

## 星数曲线

```mermaid
xychart-beta
    title "heubme2020/datasinking 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-15", "2026-12-24"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-25 24 → 2026-12-24 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `674c811fcaf5` · [字段定义](../../DATASET.md)*
