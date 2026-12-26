# arkeodev/scraper

⭐ 14 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/arkeodev/scraper) · 个人维护

**基于 RAG 的网页抓取与问答 Streamlit 应用**

mole 是一个 Streamlit 应用，用 Playwright 抓取指定网页的文本内容（抓取前检查 robots.txt），借助 llama-index 做向量索引与检索，构成 RAG 架构；用户输入 URL 完成抓取后，可就该站点提问，应用检索相关片段构造上下文并送入 LLM 生成回答，支持按网站语言选择嵌入模型。需要 Python 3.12+，可通过 Streamlit Community 云端直接访问或本地部署运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Playwright 抓取网页文本并检查 robots.txt 遵守站点规则
- llama-index 实现向量索引与检索的 RAG 问答
- 按所选网站语言选择对应嵌入模型
- 提供 Streamlit Community 托管的在线访问地址

## 适用场景

- 输入网页 URL 后用自然语言提问，获取该页面内容相关的回答
- 对目标网站内容做抓取并建立向量索引供检索问答

## 场景标签

`网页抓取` `RAG` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L8: mole is a Streamlit app designed to facilitate web scraping, data storage, and question answering using LLMs for nat
> L13: - **Intelligent Q&A**: Employs a RAG architecture, integrating scraping with question-answering capabilities using 

## 星数曲线

```mermaid
xychart-beta
    title "arkeodev/scraper 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-25 14 → 2026-12-26 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f5136504dec5` · [字段定义](../../DATASET.md)*
