# lightseekorg/tokenspeed

⭐ 3,115 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lightseekorg/tokenspeed) · [官网](https://lightseek.org/tokenspeed/) · 组织维护

**面向 agentic 工作负载的 LLM 推理引擎**

LightSeek 基金会维护的开源 LLM 推理引擎，定位服务生产环境的 agentic 工作负载。架构上由 C++ 控制平面（调度器，以有限状态机与编译期类型系统管理请求生命周期和 KV cache）与 Python 执行平面组成，内核通过可插拔的公共 API 与注册表提供，包括针对 Blackwell 的 MLA 实现；请求路径经 Rust 侧 SMG/Dynamo 驱动，无 Python。采用 MIT 许可，安装方式（nightly wheels/源码）指向入门指南，README 未直接给出命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- C++ 控制平面与 Python 执行平面分离，调度以有限状态机实现
- 可插拔内核子系统：公共 API、集中注册表与异构加速器插件机制
- Rust 入口经 msgpack 驱动引擎，请求路径无 Python
- 已加入 PyTorch Ecosystem Landscape

## 适用场景

- 为生产环境的 agentic 应用部署 LLM 推理服务
- 在 NVIDIA/AMD 加速器上运行大型 MoE 模型推理
- 需要可复用 KV cache 调度的长会话服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: TokenSpeed is a speed-of-light LLM inference engine designed for **agentic workloads**, with TensorRT-LLM-level perf
> L24: > TokenSpeed is an open source LLM inference engine and the first to separate the control plane from the execution 
> L28: More importantly, TokenSpeed is the **Switzerland** of open-source LLM inference engines: neutral because it's back

## 星数曲线

```mermaid
xychart-beta
    title "lightseekorg/tokenspeed 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2934 --> 3131
    line [2950, 2958, 2964, 2969, 2971, 2973, 2977, 2982, 2985, 3016, 3029, 3031, 3038, 3043, 3045, 3049, 3052, 3053, 3062, 3064, 3069, 3074, 3075, 3081, 3104, 3115]
```

2026-11-24 2,950 → 2026-12-23 3,115（+165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d7de664bd9cb` · [字段定义](../../DATASET.md)*
