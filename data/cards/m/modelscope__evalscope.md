# modelscope/evalscope

⭐ 3,842 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/modelscope/evalscope) · [官网](https://modelscope.github.io/evalscope/) · 组织维护 · 中文 README

**ModelScope 出品的大模型评测与压测框架**

ModelScope 开源的模型评测与负载测试框架，支持语言/多模态模型、Agent、嵌入与重排模型及图像生成器。内置覆盖知识、推理、编码、多模态的基准（MMLU、GPQA、AIME、HumanEval、MMMU 等），支持本地检查点与 OpenAI 兼容服务接入、自定义数据与裁判模型、Docker/E2B 沙箱中的 Agent 评测、多轮对话压测、Arena 对战排名，以及 React+Vite 的 WebUI 结果分析。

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

- 覆盖 LLM/VLM/AIGC 及嵌入、重排模型的评测基准集
- Agent 评测：Claude Code/Codex CLI 桥接、工具调用回放、Docker/E2B 沙箱
- 负载测试测延迟吞吐并自动寻找满足服务目标的并发数
- Arena 模式报告胜率与 Elo 排名，WebUI 可视化对比

## 适用场景

- 发布前对模型跑一套标准化基准并对比基线
- 对模型服务做多轮对话压测找并发上限
- 在沙箱中评测 Agent 的工具调用与代码能力
- 用裁判模型评估开放式问答并诊断失败案例

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: **EvalScope** is an open-source framework from ModelScope for model evaluation and load testing. It supports langua
> L27: - **🧩 Model access** supports local checkpoints and OpenAI-compatible services, as well as embedding, reranker and 
> L30: - **⚡ Load testing** measures latency and throughput for multi-turn conversations or replayed traffic and finds con

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/evalscope 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 3706 --> 3854
    line [3718, 3727, 3739, 3740, 3743, 3746, 3748, 3753, 3763, 3769, 3774, 3775, 3777, 3785, 3797, 3800, 3804, 3809, 3813, 3821, 3824, 3829, 3833, 3839, 3842]
```

2026-11-23 3,718 → 2026-12-22 3,842（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `621420583bde` · [字段定义](../../DATASET.md)*
