# olivia0401/parent-check

⭐ 18 · Python · 推送 2026-11-05 · [GitHub](https://github.com/olivia0401/parent-check) · 个人维护 · 中文 README

**面向长者的双语防诈骗求证 Web 应用**

ScamShield for Parents（爸妈求证）是一个中英双语 Web 应用，帮助老年人核验可疑短信、链接、健康文章或截图是否像诈骗。采用分层结构：确定性规则引擎（关键词/黑名单/语义启发式）设定风险下限，Gemini 工具调用 agent 作为第二意见，可检索 pgvector 中的双语诈骗知识库并检查电话号码；独立 verifier agent 组成 LangGraph 状态机。各层只能上调风险不能下调，无 API key 时降级为纯规则运行。部署于 AWS EC2（Docker Compose + Caddy + Postgres/pgvector + Redis），CI 中以不对称阈值评测把关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则引擎设定风险下限，LLM agent 只能上调风险
- LangGraph 状态机上的 analyst + verifier 双 agent 流水线
- pgvector + HNSW 索引的双语诈骗案例检索
- 支持文本、链接与截图（OCR）三种输入

## 适用场景

- 帮父母核验可疑短信或健康文章
- 截图识别诈骗信息并生成给子女的确认消息
- 按电话号码归属分类判断风险

## 场景标签

`RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L5: **A bilingual web app that helps older adults check whether a message, link,
> L37: *floor* that AI can raise but never lower, and a Gemini **tool-calling agent**
> L119: The pipeline is a **LangGraph** `StateGraph` with three nodes and a conditional

## 星数曲线

```mermaid
xychart-beta
    title "olivia0401/parent-check 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 19
    line [10, 11, 12, 13, 15, 16, 17, 18, 18]
```

2026-12-10 10 → 2027-01-01 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `1c69f61e3958` · [字段定义](../../DATASET.md)*
