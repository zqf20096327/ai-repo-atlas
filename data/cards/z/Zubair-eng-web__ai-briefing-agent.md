# Zubair-eng-web/ai-briefing-agent

⭐ 7 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/Zubair-eng-web/ai-briefing-agent) · 个人维护 · 中文 README

**多智能体新闻简报系统：自动收集RSS/YouTube并生成每日摘要与提醒**

以 LangGraph 编排的自动化信息简报流水线：从 RSS 源和 YouTube 频道收集文章与视频转录，用 TF-IDF 相似度合并同一事件的多源报道，调用 Google Gemini 生成 2-3 句摘要、优先级与情感分析，按排序发送每日邮件摘要、Critical 级突发提醒（邮件与 Telegram）和每周报告。附带 FastAPI REST 接口、Streamlit 仪表盘、带引用的 RAG 研究问答，以及多步研究 agent。支持用户账户、个人兴趣重排序与每用户摘要；默认 SQLite，支持 PostgreSQL，部署在 Render 并由 GitHub Actions 定时触发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LangGraph 编排的条件化每日流水线（无新内容时跳过 API 调用）
- RAG 研究问答与带引用的多步研究 agent，支持罗马乌尔都语/印地语提问
- TF-IDF 去重合并多源报道，附来源可信度与 claim check 标注
- 600+ 离线自动化测试（87% 覆盖率），CI 带 lint 与覆盖率门禁

## 适用场景

- 把多个新闻站点和 YouTube 频道聚合为每日排序邮件摘要
- Critical 级突发新闻即时推送到邮箱和 Telegram
- 对已收集的新闻进行带引用来源的问答与研究
- 按个人兴趣获得重排序的个性化信息流

## 场景标签

`多智能体` `RAG` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: > An autonomous multi-agent AI system that reads news and YouTube for you, analyzes everything with Google Gemini, a
> L44: The daily pipeline is orchestrated with **LangGraph**: conditional edges skip all work (and all API calls) when not
> L48: Python 3.11, FastAPI, LangGraph, Google Gemini (summaries, analysis, embeddings), scikit-learn, SQLAlchemy with Ale

## 星数曲线

```mermaid
xychart-beta
    title "Zubair-eng-web/ai-briefing-agent 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-20 7 → 2026-12-22 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7ecd6fc60ab9` · [字段定义](../../DATASET.md)*
