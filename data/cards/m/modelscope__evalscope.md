# modelscope/evalscope

⭐ 3,833 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/modelscope/evalscope) · [官网](https://modelscope.github.io/evalscope/) · 组织维护

**面向开发者的 LLM/VLM/Agent 评测与压测框架**

ModelScope 出品的开源模型评测框架，覆盖语言模型、多模态模型、Agent、嵌入/重排模型与图像生成器。支持在公开基准（MMLU、GPQA、HumanEval、MMMU 等）或自定义数据上对比模型；Agent 评测可在 Docker/E2B 沙箱运行代码并回放工具调用；附带负载压测（延迟/吞吐）、Arena 对比（胜率与 Elo）、React+Vite Web 看板查看逐条回答与得分，并可扩展接入 OpenCompass、VLMEvalKit、RAGEval 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖知识/推理/代码/多模态等大量基准，含 SWE-bench 系列与 τ-bench 系列
- Agent 评测模式：多轮 AgentLoop、工具调用、Docker/E2B 沙箱、轨迹记录与回放
- 负载压测模块测多轮对话延迟与吞吐，支持并发阈值寻找
- Arena 模式基于基线对比候选回答并输出胜率与 Elo 排名

## 适用场景

- 训练后在自有数据上对比模型回答变化
- 评估代码 Agent 在 SWE-bench 等基准上的表现
- 压测模型服务的多轮对话延迟与吞吐
- 用 Arena 在同一问题上做模型间胜负对比

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: **EvalScope** is an open-source framework from ModelScope for evaluating language and multimodal models, agents, em
> L27: - **🧩 Model access** supports local checkpoints and OpenAI-compatible services, as well as embedding, reranker and 
> L30: - **⚡ Load testing** measures latency and throughput for multi-turn conversations or replayed traffic and finds con

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/evalscope 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 3704 --> 3844
    line [3716, 3715, 3718, 3727, 3739, 3740, 3743, 3746, 3748, 3753, 3763, 3769, 3774, 3775, 3777, 3785, 3797, 3800, 3804, 3809, 3813, 3821, 3824, 3829, 3833]
```

2026-11-21 3,716 → 2026-12-20 3,833（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `26d0c4ed52de` · [字段定义](../../DATASET.md)*
