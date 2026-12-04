# Nikhil-creat/exomind-x

⭐ 4 · HTML · 推送 2026-11-07 · [GitHub](https://github.com/Nikhil-creat/exomind-x) · [官网](https://exomind-x.vercel.app) · 个人维护

**面向天文科研的多智能体系外行星候选信号分类平台**

基于 FastAPI 的系外行星发现平台：用双分支 1D-CNN（ExoNet-V2）对 Kepler DR24 凌星信号分类，模糊样本经多智能体图（Ingestion→Classifier→Diagnostic→RAG）复核，RAG（当前 BM25，Qdrant 密集检索计划中）为判定提供检索依据，概率 0.45–0.55 的不确定样本路由到专家标注队列（HITL）。提供 predict/analyze/batch/rag 等 REST API，支持 Docker 与 Vercel/Render 部署；README 说明线上 demo 使用启发式评分器，PyTorch 模型经 ONNX 替换。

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

- 双分支 1D-CNN（全局 2001 + 局部 201 视图 + 3 元数据特征），支持 MLflow 与 ONNX 导出
- 多智能体流水线含次级食与 V 形凌星检查
- HITL 队列将 0.45≤P≤0.55 样本路由给专家标注
- Token-bucket 限流、Prometheus /metrics 与 GitHub Actions CI

## 适用场景

- 对 Kepler DR24 凌星信号批量分类并获取 API 结果
- 将不确定样本送入专家标注队列做人工复核
- 部署 Docker 或 Vercel/Render 运行推理服务

## 场景标签

`多智能体` `RAG` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L6: Classifies Kepler transit signals with a dual-branch 1D-CNN, vets ambiguous cases with a multi-agent graph, grounds 
> L18: |Agents|Ingestion → Classifier → Diagnostic → RAG, with secondary-eclipse and V-shape checks|
> L20: |HITL|0.45 ≤ P ≤ 0.55 routed to expert labeling|

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/exomind-x 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-04 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `da0dab38f5ec` · [字段定义](../../DATASET.md)*
