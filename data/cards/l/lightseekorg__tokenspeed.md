# lightseekorg/tokenspeed

⭐ 3,081 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/lightseekorg/tokenspeed) · [官网](https://lightseek.org/tokenspeed/) · 组织维护

**面向 agentic 负载的开源 LLM 推理引擎**

由非营利 LightSeek 基金会维护的开源 LLM 推理引擎，面向生产环境的 agentic 负载。核心组件包括：C++ 控制面与 Python 执行面分离的调度器（请求生命周期与 KV 缓存以有限状态机建模，编译期类型系统保障资源安全）、可插拔分层内核系统（含 Blackwell 上的 MLA 实现）、由 SMG 与 Dynamo 从 Rust 经 msgpack 驱动、请求路径无 Python 的入口。已加入 PyTorch 生态，安装需参照入门指南获取 nightly wheel 或源码构建。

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

- 控制面（C++ 有限状态机）与执行面（Python）分离的架构
- 可插拔内核系统与集中注册表，含 Blackwell 上的 MLA 实现
- 请求路径无 Python，由 Rust 经 msgpack 线协议驱动
- 已加入 PyTorch Ecosystem Landscape

## 适用场景

- 为生产环境的 agentic 应用部署 LLM 推理服务
- 在 NVIDIA Blackwell 或 AMD MI355X 等 GPU 上运行推理
- 需要编译期 KV 缓存资源安全保证的服务场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: TokenSpeed is a speed-of-light LLM inference engine designed for **agentic workloads**, with TensorRT-LLM-level perf
> L28: More importantly, TokenSpeed is the **Switzerland** of open-source LLM inference engines: neutral because it's back

## 星数曲线

```mermaid
xychart-beta
    title "lightseekorg/tokenspeed 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2931 --> 3094
    line [2944, 2950, 2958, 2964, 2969, 2971, 2973, 2977, 2982, 2985, 3016, 3029, 3031, 3038, 3043, 3045, 3049, 3052, 3053, 3062, 3064, 3069, 3074, 3075, 3081]
```

2026-11-22 2,944 → 2026-12-21 3,081（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1f9843a14cbc` · [字段定义](../../DATASET.md)*
