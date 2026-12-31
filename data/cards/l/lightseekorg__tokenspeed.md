# lightseekorg/tokenspeed

⭐ 3,199 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lightseekorg/tokenspeed) · [官网](https://lightseek.org/tokenspeed/) · 组织维护

**面向 agentic 负载的 LLM 推理引擎**

TokenSpeed 是开源 LLM 推理引擎，面向生产环境的 agentic 工作负载。核心组件包括：C++ 控制平面与 Python 执行平面分离的调度器，请求生命周期与 KV 缓存以有限状态机编码并在编译期强制安全复用；可插拔分层内核系统，含 Blackwell 上的 MLA 实现；Rust 驱动的入口点，请求路径无 Python。由非营利 LightSeek Foundation 维护，获 NVIDIA 与 AMD 硬件与工程支持，MIT 许可发布，提供 nightly wheel 与源码安装路径。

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

- 控制平面（C++ 状态机）与执行平面（Python）分离的调度架构
- 可插拔内核系统与集中注册表，含 Blackwell 上的 MLA 实现
- 请求路径无 Python，由 Rust 经 msgpack wire 驱动
- MIT 许可，加入 PyTorch Ecosystem Landscape

## 适用场景

- 为生产环境 agentic 应用部署 LLM 推理服务
- 在 NVIDIA/AMD GPU 上运行模型并做 Day 0 支持
- 研究推理引擎的调度与内核架构

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L7: TokenSpeed is a speed-of-light LLM inference engine designed for **agentic workloads**, with TensorRT-LLM-level perf
> L24: > TokenSpeed is an open source LLM inference engine and the first to separate the control plane from the execution 
> L28: More importantly, TokenSpeed is the **Switzerland** of open-source LLM inference engines: neutral because it's back

## 星数曲线

```mermaid
xychart-beta
    title "lightseekorg/tokenspeed 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2955 --> 3221
    line [2977, 2982, 2985, 3016, 3029, 3031, 3038, 3043, 3045, 3049, 3052, 3053, 3062, 3064, 3069, 3074, 3075, 3081, 3104, 3115, 3126, 3137, 3141, 3142, 3150, 3158, 3199]
```

2026-12-02 2,977 → 2026-12-31 3,199（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2e85d6dadac8` · [字段定义](../../DATASET.md)*
