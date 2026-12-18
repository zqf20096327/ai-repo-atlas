# lightseekorg/tokenspeed

⭐ 3,069 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/lightseekorg/tokenspeed) · [官网](https://lightseek.org/blog/lightseek-tokenspeed.html) · 组织维护

**面向 agentic 工作负载的开源 LLM 推理引擎**

由非营利组织 LightSeek Foundation 维护的 LLM 推理引擎，面向生产环境的 agentic 工作负载。核心组件包括：C++ 控制平面与 Python 执行平面分离的调度器，请求生命周期与 KV 缓存以有限状态机建模并在编译期由类型系统保证资源安全；带公共 API 与中心注册表的可插拔内核系统（含面向 Blackwell 的 MLA 实现）；由 SMG 与 Dynamo 通过 Rust 驱动、请求路径上无 Python 的入口。已加入 PyTorch Ecosystem，README 提供夜间构建与入门文档入口，安装细节指向外部指南。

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

- 控制平面（C++ 有限状态机）与执行平面（Python）分离的架构
- 可插拔分层内核系统，含 MLA（Multi-head Latent Attention）实现
- Rust 经 msgpack 驱动引擎，请求路径无 Python
- 由 LightSeek Foundation 维护，获 NVIDIA 与 AMD 的硬件与工程支持

## 适用场景

- 为 agentic 应用部署生产级 LLM 推理服务
- 在 NVIDIA Blackwell / AMD Instinct 等 GPU 平台上运行大模型推理
- 在 PyTorch 生态中选型推理引擎时作为候选了解其架构

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: TokenSpeed is a speed-of-light LLM inference engine designed for **agentic workloads**, with TensorRT-LLM-level perf
> L21: TokenSpeed takes a fundamentally different architectural approach from existing LLM inference engines. The **PyTorc
> L64: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "lightseekorg/tokenspeed 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2923 --> 3082
    line [2936, 2941, 2944, 2950, 2958, 2964, 2969, 2971, 2973, 2977, 2982, 2985, 3016, 3029, 3031, 3038, 3043, 3045, 3049, 3052, 3053, 3062, 3064, 3069]
```

2026-11-19 2,936 → 2026-12-18 3,069（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ee71bffcc855` · [字段定义](../../DATASET.md)*
