# ahmedEid1/lumen

⭐ 94 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/ahmedEid1/lumen) · 个人维护

**多智能体将一句话目标转为私人课程并带 RAG 导师授课**

面向学习者的双角色电子学习平台：引导式 AI 问卷把模糊目标转为结构化学习简报，六阶段 authoring 编排在 45–90 秒内生成 4 模块 16 课的私人课程；课程内 RAG 导师按课程范围检索并附课程引用作答，规划器在五个子代理间调度。每次 LLM 调用记录 token、成本与时延到 llm_calls 表，用户可逐步查看规划与检索审计。支持 BYOK（OpenAI/Anthropic/Groq/Mistral 白名单），无密钥时回退 noop 提供者；托管演示已于 2026-10-30 下线，可本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六阶段多代理 authoring 管线（researcher→outliner→critic→reviser→drafter→final-critic），无 LangChain
- 课程范围 RAG 检索，pgvector HNSW 余弦 top-k，ACL 检查在同一 SQL 查询内，答案附课程引用
- 导师规划器在 retriever/web_searcher/code_runner/quiz_generator/concept_explainer 五个子代理间调度
- 公开 LLM-as-judge 评测（3 套件、30+10+10 条），弱分完整公布并可用 make eval 重跑

## 适用场景

- 用一句话生成自己的私人学习课程并由 RAG 导师辅导
- 逐步查看导师回答的规划步骤、工具调用与检索相似度审计
- 通过 MCP 客户端（如 Claude Desktop）调用课程目录、导师问答与课程创建工具
- 在自有模型密钥上运行完整课程构建与评测流程

## 场景标签

`多智能体` `RAG` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Type a one-sentence learning goal. An AI orchestrator builds you a private course (45–90 s for 10 lessons),
> L23: A **learner-owned, two-role e-learning platform** — every signed-in user runs the whole loop themselves; `admin` on
> L29: |**Learn**|A **course-scoped RAG tutor** answers with lesson citations and a visible tool-call trace|

## 星数曲线

```mermaid
xychart-beta
    title "ahmedEid1/lumen 星数(近 8 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-19", "2026-11-28"]
    y-axis "stars" 89 --> 95
    line [90, 91, 92, 90, 92, 93, 94, 94]
```

2026-10-26 90 → 2026-11-28 94（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `80fa4f8afe4a` · [字段定义](../../DATASET.md)*
