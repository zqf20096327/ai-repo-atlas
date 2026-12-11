# NaniToka/bhashasentry-research

⭐ 9 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/NaniToka/bhashasentry-research) · [官网](https://github.com/NaniToka/bhashasentry-research#readme) · 个人维护

**面向 11 种印度语言的 RAG 可靠性审计与幻觉检测研究框架**

针对跨语言（印度语查询→英语语料检索）RAG 流水线的事实可靠性问题，逐阶段审计查询理解、检索、证据利用、生成、跨语言一致性与校准六个环节：以 CLETR 联合评分结合检索相关性、claim 级 NLI 支持度与跨语言一致性，配合 Conformal Risk Control 与三级选择性弃答（ANSWER/WARN/ABSTAIN）。面向研究 11 种印度语言场景的开发者与科研人员，随附 FastAPI 微服务、Streamlit 检查面板、Docker 配置与 34 个回归测试，并提出 RQ1–RQ6 六个研究问题。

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

- CLETR 多信号联合评分（检索相关性 + claim 级 NLI + 跨语言一致性）
- Conformal Risk Control 风险上界与 ANSWER/WARN/ABSTAIN 三级选择性弃答
- 混合检索：ColBERT MaxSim + Indic HyDE + BM25 + MMR/RRF
- Claim Dependency DAG 与 A–F 六阶段错误归因诊断

## 适用场景

- 审计面向印度语用户的跨语言 RAG 系统的幻觉问题
- 定位事实错误发生在检索、生成还是校准环节
- 为多语言问答系统配置基于风险控制的拒答策略

## 场景标签

`RAG` `科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: > **Multilingual AI systems frequently hallucinate dates, numbers, and entities—or contradict themselves across Indi
> L9: - **Production-Ready Research Stack**: Ships with a FastAPI microservice, interactive Streamlit inspection cockpit, 

## 星数曲线

```mermaid
xychart-beta
    title "NaniToka/bhashasentry-research 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-11"]
    y-axis "stars" 7 --> 10
    line [8, 9, 9]
```

2026-12-02 8 → 2026-12-11 9（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `78093f90e129` · [字段定义](../../DATASET.md)*
