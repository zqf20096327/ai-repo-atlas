# modelscope/evalscope

⭐ 3,850 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/modelscope/evalscope) · [官网](https://modelscope.github.io/evalscope/) · 组织维护 · 中文 README

**面向开发者的 LLM/VLM/AIGC 评测与性能压测框架**

EvalScope 是 ModelScope 开源的模型评测与负载测试框架，支持语言模型、多模态模型、Agent、嵌入模型、重排序模型与图像生成模型。提供基准测试（MMLU、GPQA、AIME、HumanEval、MMMU 等）、自定义评测（自有数据、提示、答案抽取规则与指标，可用裁判模型）、Agent 评测（Docker/E2B 沙箱运行代码、记录工具调用轨迹）、压测（时延/吞吐/并发）与 Arena 对比（胜率与 Elo）。通过 OpenAI 兼容服务或本地 checkpoint 接入模型，另提供 React WebUI 与 OpenCompass/VLMEvalKit/RAGEval 后端集成。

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

- 覆盖知识/推理/代码/多模态基准，含 SWE-bench、τ²-bench 等 Agent 基准
- Agent 评测模式：多轮 AgentLoop、Docker/E2B 沙箱、工具调用轨迹记录与回放
- 负载测试：多轮对话时延吞吐测量与 SLA 并发自调
- Arena 基线对比输出胜率与 Elo 排名；支持 OpenTelemetry trace 导入

## 适用场景

- 上线前对 LLM/VLM 做多基准评测并生成可视化报告
- 对模型 API 服务做多轮对话压测找并发上限
- 评测 Claude Code、Codex 等现成 Agent 的工具调用能力
- 用 Arena 与基线模型做同题胜率对比

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: **EvalScope** is an open-source framework from ModelScope for model evaluation and load testing. It supports langua
> L29: - **📝 Custom evaluations** let you supply your own data, prompts, answer extraction rules and metrics. Use a judge 
> L30: - **⚡ Load testing** measures latency and throughput for multi-turn conversations or replayed traffic and finds con

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/evalscope 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3715 --> 3862
    line [3727, 3739, 3740, 3743, 3746, 3748, 3753, 3763, 3769, 3774, 3775, 3777, 3785, 3797, 3800, 3804, 3809, 3813, 3821, 3824, 3829, 3833, 3839, 3842, 3845, 3850]
```

2026-11-25 3,727 → 2026-12-24 3,850（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0c5b61bf1130` · [字段定义](../../DATASET.md)*
