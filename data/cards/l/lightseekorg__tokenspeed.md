# lightseekorg/tokenspeed

⭐ 2,973 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/lightseekorg/tokenspeed) · [官网](https://lightseek.org/blog/lightseek-tokenspeed.html) · 组织维护

**面向 agentic 负载的开源 LLM 推理引擎**

TokenSpeed 是一个开源 LLM 推理引擎，针对 agentic 工作负载设计。核心组件包括 C++ 控制平面（有限状态机管理请求生命周期与 KV cache）加 Python 执行平面的调度器、可插拔的分层 kernel 系统（含 Blackwell 上的 MLA 实现）、以及由 Rust 驱动 msgpack 线协议的入口层。由非营利 LightSeek Foundation 维护，获 NVIDIA、AMD 等厂商硬件与工程支持，提供 pip/uv 安装的 nightly 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 控制平面（C++ 状态机）与执行平面（Python）分离的架构
- 可插拔分层 kernel 系统与 MLA 实现
- 请求路径无 Python，Rust 经 msgpack 驱动引擎
- 由非营利基金会维护，获 NVIDIA 与 AMD 支持

## 适用场景

- 生产环境 agentic 应用的 LLM 推理服务
- 在 NVIDIA/AMD GPU 上部署大模型推理
- 需要 Day 0 服务前沿开源模型的团队

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: TokenSpeed is a speed-of-light LLM inference engine designed for **agentic workloads**, with TensorRT-LLM-level perf
> L9: - **Scheduler**: C++ control plane and Python execution plane. Request
> L26: More importantly, TokenSpeed is the **Switzerland** of open-source LLM inference engines: neutral because it's back

## 星数曲线

```mermaid
xychart-beta
    title "lightseekorg/tokenspeed 星数(近 26 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 2760 --> 2992
    line [2814, 2819, 2824, 2829, 2832, 2841, 2779, 2888, 2914, 2919, 2920, 2924, 2925, 2931, 2930, 2931, 2936, 2941, 2944, 2950, 2958, 2964, 2969, 2971, 2973, 2973]
```

2026-10-28 2,814 → 2026-11-30 2,973（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `965fe6efd8f6` · [字段定义](../../DATASET.md)*
