# jsdhwfmax/EvalForge

⭐ 172 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/jsdhwfmax/EvalForge) · 个人维护

**RAG 应用发布前的离线评估证据与质量门禁工具**

EvalForge 把 AI 评估结果转换为可审查的发布证据：导入 promptfoo、Ragas 或 DeepEval 的结果，按版本化策略执行阈值与基线对比门禁，并输出 JSON、JUnit、SARIF、Markdown 报告供 CI 使用。门禁离线运行，仅两个直接依赖，无需托管账户；内置 BM25/向量/混合检索的 RAG 评估器可在无模型密钥下复现完整流程。提供 PyPI 包、FastAPI 服务、CLI、Streamlit 面板与 GitHub 复合 Action。当前为 v0.6.0 alpha，尚在寻求经独立验证的下沉采用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 评估器中立的版本化 JSON 证据与 JSON Schema
- 门禁输出 JSON/JUnit XML/SARIF 2.1.0 报告并在回归时返回非零退出码
- 数据集指纹、配置快照与指标版本标识保障基线可比性
- SHA-256 输入/策略摘要的审计证据

## 适用场景

- 在 CI 中用阈值和基线对比拦截 RAG 质量回归
- 统一 promptfoo/Ragas/DeepEval 等不同评估框架的结果格式
- 为发布流程留档机器可读的质量证据

## 场景标签

`模型评测` `RAG` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L12: EvalForge turns AI evaluation results into reviewable release evidence. Import promptfoo, Ragas, or supported DeepE
> L24: EvalForge provides that missing, deliberately narrow interoperability layer. It does not try to replace Ragas, Deep

## 星数曲线

```mermaid
xychart-beta
    title "jsdhwfmax/EvalForge 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-20", "2026-12-31"]
    y-axis "stars" 170 --> 195
    line [193, 181, 172, 172]
```

2026-12-01 193 → 2026-12-31 172（-21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3580b0f37ecc` · [字段定义](../../DATASET.md)*
