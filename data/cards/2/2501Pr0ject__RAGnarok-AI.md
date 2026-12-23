# 2501Pr0ject/RAGnarok-AI

⭐ 21 · Python · AGPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/2501Pr0ject/RAGnarok-AI) · [官网](https://ra-gnarok-ai-q3an.vercel.app) · 组织维护

**本地运行的 RAG 流水线评测框架，无需 API key**

面向构建 RAG 应用的开发者：在本地对检索与生成质量做评测、基准测试与生产监控。核心机制包括检索指标（Precision@K/Recall@K/MRR/NDCG）、基于 Prometheus 2 的本地 LLM-as-Judge 多维评分（忠实度/相关性/幻觉/完整性，支持按自有标注校准）、批量评测断点续跑、漂移检测与 A/B 测试，以及 CLI/JSON 输出与 CI 门禁。要求本地运行 Ollama，数据不出机器；LLM-as-Judge 在 Apple M2 16GB 上单次评测约 20-30 秒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 本地运行，依赖 Ollama，无 API key、数据不出本机
- Prometheus 2 LLM-as-Judge 评分并支持与自有标注做校准（kappa、误差率、阈值调优）
- BatchEvaluator 断点续跑：崩溃后恢复已评测查询，仅重算剩余部分
- 固定采样参数（temperature=0、seed、8192 ctx）并检测 Ollama 提示截断，保证可复现

## 适用场景

- 在 CI/CD 中对 RAG 流水线做回归测试与质量门禁
- 医疗/法律等敏感数据场景下不外传文档的本地评测
- 对比不同嵌入模型或 RAG 配置的效果
- 生产环境追踪延迟、漂移与 A/B 测试

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L3:  Local-first RAG evaluation framework for LLM applications
> L41: **ragnarok-ai** is a lightweight, local-first framework to evaluate RAG pipelines.
> L82: |**Engineering tool, not a notebook**|CLI-first, JSON output, exit codes, `--fail-under` CI gates, regression detec

## 星数曲线

```mermaid
xychart-beta
    title "2501Pr0ject/RAGnarok-AI 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-13", "2026-12-23"]
    y-axis "stars" 14 --> 22
    line [15, 17, 18, 19, 21, 21]
```

2026-11-24 15 → 2026-12-23 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9a2678e1e73f` · [字段定义](../../DATASET.md)*
