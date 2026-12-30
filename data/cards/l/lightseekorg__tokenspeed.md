# lightseekorg/tokenspeed

⭐ 3,158 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/lightseekorg/tokenspeed) · [官网](https://lightseek.org/tokenspeed/) · 组织维护

**面向 agentic 工作负载的开源 LLM 推理引擎**

TokenSpeed 是由非营利 LightSeek Foundation 维护的开源 LLM 推理引擎，面向生产环境的 agentic 工作负载。架构上分离控制平面（C++ 有限状态机，编译期用类型系统保证请求生命周期与 KV 缓存安全）与执行平面（Python）；内核作为模块化子系统提供可移植 API、集中注册表与插件机制，支持异构加速器；请求路径经 Rust 驱动、无 Python。采用 MIT 单一许可，提供 nightly wheel 与源码安装途径，已加入 PyTorch Ecosystem。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 控制平面（C++ 状态机）与执行平面（Python）分离架构
- 可插拔分层内核系统，含 Blackwell 上的 MLA 实现
- 请求路径无 Python，由 Rust 经 msg wire 驱动
- MIT 许可，由非营利基金会维护

## 适用场景

- 生产环境部署 agentic 工作负载的 LLM 推理服务
- 在 NVIDIA/AMD 加速器上运行 Kimi、GLM、Qwen 等模型的推理
- 需要内核级定制与插件扩展的推理引擎二次开发

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: TokenSpeed is a speed-of-light LLM inference engine designed for **agentic workloads**, with TensorRT-LLM-level perf
> L24: > TokenSpeed is an open source LLM inference engine and the first to separate the control plane from the execution 

## 星数曲线

```mermaid
xychart-beta
    title "lightseekorg/tokenspeed 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2955 --> 3176
    line [2973, 2977, 2982, 2985, 3016, 3029, 3031, 3038, 3043, 3045, 3049, 3052, 3053, 3062, 3064, 3069, 3074, 3075, 3081, 3104, 3115, 3126, 3137, 3141, 3142, 3150, 3158]
```

2026-12-01 2,973 → 2026-12-30 3,158（+185）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2d8396eb3faf` · [字段定义](../../DATASET.md)*
