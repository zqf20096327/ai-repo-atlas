# madhav669/cite-rag

⭐ 3 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/madhav669/cite-rag) · 个人维护

**带内联引用与 CI 评估的 RAG 工作台：回答可溯源**

一个基于 TypeScript 的 monorepo RAG 工作区，包含四个包：核心库提供按标题切分 Markdown 的 chunker、BM25+TF-IDF 经 RRF 融合的混合检索器、引用合成器与证据不足时的拒答守卫；服务端通过 SSE 流式输出带可点击引用标记的回答；Web 端提供语料管理与评估界面，并在每个 PR 上运行 Context Recall、Groundedness、Answer/Accuracy 三项 RAG Triad 指标，指标回退时 CI 失败。检索默认离线确定性运行，可选配置 OpenAI 兼容 LLM 增强。需 Node 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：BM25 + TF-IDF 余弦经 RRF 融合，离线确定性运行
- SSE 流式内联引用标记，链接到 Evidence Inspector
- RAG Triad 三项 CI 评估，PR 级指标回退即失败
- 证据不足阈值时自动拒答

## 适用场景

- 为文档问答系统生成带可溯源引用的回答
- 在 CI 中拦截因 prompt 或切分策略变更导致的准确率回退
- 管理语料并评估 RAG 检索与回答质量

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: 3. **RAG Triad CI Eval Pipeline (`cite-rag eval`):** Evaluates **Context Recall**, **Groundedness**, and **Answer /
> L36: |`@cite-rag/server`|`packages/server`|Node HTTP + SSE streaming server and `cite-rag` CLI (`serve`, `eval`)|

## 星数曲线

```mermaid
xychart-beta
    title "madhav669/cite-rag 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2651c3a775cb` · [字段定义](../../DATASET.md)*
