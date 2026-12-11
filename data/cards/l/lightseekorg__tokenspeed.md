# lightseekorg/tokenspeed

⭐ 3,043 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/lightseekorg/tokenspeed) · [官网](https://lightseek.org/blog/lightseek-tokenspeed.html) · 组织维护

**面向生产级 agentic 负载的开源 LLM 推理引擎**

TokenSpeed 是一个面向 agentic 工作负载的开源 LLM 推理引擎，由非营利 LightSeek Foundation 维护，已加入 PyTorch Ecosystem。核心组件包括：C++ 控制平面以有限状态机管理请求生命周期与 KV cache 并在编译期用类型系统强制资源安全复用；Python 执行平面；可插拔的分层内核系统（含 Blackwell 上的 MLA 实现）；入口由 SMG 与 Dynamo 通过 Rust 驱动，请求路径上无 Python。安装与硬件前置条件见其 getting started 指南。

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
- 可插拔分层内核系统与集中式内核注册表，含 MLA 实现
- Rust 驱动入口（SMG/Dynamo），请求路径无 Python
- 由非营利基金会维护，获 NVIDIA 与 AMD 硬件与工程支持

## 适用场景

- 为生产环境 agentic 应用部署 LLM 推理服务
- 在 NVIDIA/AMD 数据中心 GPU 上运行最新开源大模型
- 需要推理调度正确性保障的工程团队

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: TokenSpeed is a speed-of-light LLM inference engine designed for **agentic workloads**, with TensorRT-LLM-level perf
> L21: TokenSpeed takes a fundamentally different architectural approach from existing LLM inference engines. The **PyTorc

## 星数曲线

```mermaid
xychart-beta
    title "lightseekorg/tokenspeed 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2908 --> 3055
    line [2920, 2924, 2925, 2931, 2930, 2931, 2936, 2941, 2944, 2950, 2958, 2964, 2969, 2971, 2973, 2977, 2982, 2985, 3016, 3029, 3031, 3038, 3043, 3043]
```

2026-11-12 2,920 → 2026-12-11 3,043（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ad180485b51e` · [字段定义](../../DATASET.md)*
