# newfound-labs/ResearchScope

⭐ 116 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/newfound-labs/ResearchScope) · [官网](https://newfound-labs.github.io/ResearchScope/) · 组织维护

**面向CS研究者的论文情报平台：评分排序、缺口发现、投稿推荐**

以GitHub Actions日常流水线从7个数据源（arXiv、OpenAlex、ACL Anthology、OpenReview、PMLR、CVF、Semantic Scholar）抓取论文，按时效、会议档（oral/spotlight）、新颖性、作者声誉、引用质量等多信号评分，检测研究缺口，并同步到Railway PostgreSQL（驱动FastAPI REST API）与HuggingFace Hub（JSONL数据集）。前端为GitHub Pages静态站，另提供pip安装的CLI用于本地检索、保存与缺口分析；功能含会议截止日追踪、投稿venue推荐、PDF带引用对话（可选启用）。面向CS/AI研究者。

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

- 34万+论文按多信号评分与排名，工作日更新
- 7个数据源自动化采集流水线（arXiv/OpenAlex/ACL等）
- 投稿推荐：粘贴摘要输出匹配会议/期刊排名
- CLI本地检索、保存论文并列出主题缺口

## 适用场景

- 跟踪CS/AI领域最新论文并按影响力排序阅读
- 为论文摘要匹配合适的会议或期刊投稿
- 分析自己收藏论文中覆盖不足的研究缺口
- 下载论文JSONL数据集用于LLM训练或RAG

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **CS Research Intelligence Platform — 340,000+ papers, scored, ranked, and searchable.**
> L20: ResearchScope is an **open research intelligence platform** for computer science and AI. A daily GitHub Actions pip
> L88: |🤗 **LLM training data**|`papers.jsonl` + `instruct.jsonl` on HuggingFace Hub|

## 星数曲线

```mermaid
xychart-beta
    title "newfound-labs/ResearchScope 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 113 --> 117
    line [114, 115, 116, 116]
```

2026-12-13 114 → 2027-01-02 116（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `472161e1c420` · [字段定义](../../DATASET.md)*
