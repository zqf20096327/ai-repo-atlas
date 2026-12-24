# newfound-labs/ResearchScope

⭐ 115 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/newfound-labs/ResearchScope) · [官网](https://newfound-labs.github.io/ResearchScope/) · 个人维护

**面向 CS 研究者的论文情报平台：评分、排序与缺口发现**

面向计算机科学与 AI 研究者的开放论文情报平台：每日 GitHub Actions 流水线从 arXiv、OpenAlex、ACL Anthology 等 7 个数据源抓取 340,000+ 论文，按时效、会议层级、新颖性、作者声望、引用质量等多信号评分排序，检测研究缺口并推荐投稿会议。同步到 Railway PostgreSQL（驱动 FastAPI REST API）与 Hugging Face JSONL 数据集；提供 pip 安装的本地 CLI（搜索、保存、缺口分析），Web 端含会议截止时间倒计时、全文检索、账号收藏与 PDF 论文对话（需配置 provider key）。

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

- 7 数据源每日抓取，340,000+ 论文多信号评分排序
- 3 层研究缺口抽取与会议/期刊推荐器
- REST API 提供全文检索、收藏与流式带引用论文对话
- CLI 支持本地搜索、保存与缺口主题分析

## 适用场景

- 按影响力排序快速筛选值得读的 CS 论文
- 投稿前粘贴摘要获取会议与期刊匹配建议
- 追踪 A*/A 类会议截止时间
- 下载 JSONL 数据集用于 LLM 预训练或 RAG

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L20: ResearchScope is an **open research intelligence platform** for computer science and AI. A daily GitHub Actions pip
> L85: |💬 **Chat with Paper**|Authenticated split-screen PDF chat with page citations and cross-device history (provider-c
> L86: |🕳 **Research gaps**|3-layer extraction: explicit, pattern-detected, and starter ideas|

## 星数曲线

```mermaid
xychart-beta
    title "newfound-labs/ResearchScope 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-21", "2026-12-24"]
    y-axis "stars" 113 --> 116
    line [114, 115, 115]
```

2026-12-13 114 → 2026-12-24 115（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `60c85f0bce1b` · [字段定义](../../DATASET.md)*
