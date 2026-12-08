# lightseekorg/tokenspeed

⭐ 3,031 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/lightseekorg/tokenspeed) · [官网](https://lightseek.org/blog/lightseek-tokenspeed.html) · 组织维护

**面向 agentic 负载的 LLM 推理引擎**

TokenSpeed 是由非营利 LightSeek Foundation 维护的开源 LLM 推理引擎，面向生产环境的 agentic 负载。架构上以 C++ 有限状态机实现控制平面、Python 实现执行平面，通过类型系统在编译期强制请求生命周期与 KV cache 的安全资源复用；请求路径上无 Python。内核采用可插拔模块化设计，含 Blackwell 上面向 agentic 负载的 MLA 实现。README 未给出直接安装命令，安装与硬件前提指向外部入门指南，部署按模型配方、并行扩展等任务组织文档。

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

- 控制平面/执行平面分离：C++ 状态机控制面 + Python 执行面，请求路径无 Python
- 编译期类型系统强制 KV cache 安全复用
- 可插拔分层内核系统与集中注册表，含 Blackwell 上的 MLA 实现
- 由 LightSeek Foundation 维护，获 NVIDIA、AMD 等厂商硬件与工程支持

## 适用场景

- 为 agentic 生产工作负载部署 LLM 推理服务
- 在 GB200/GB300/MI355X 等加速器上运行大模型推理
- 按模型家族查找对应的启动配置与并行部署方案

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: TokenSpeed is a speed-of-light LLM inference engine designed for **agentic workloads**, with TensorRT-LLM-level perf
> L22: > TokenSpeed is an open source LLM inference engine and the first to separate the control plane from the execution 
> L26: More importantly, TokenSpeed is the **Switzerland** of open-source LLM inference engines: neutral because it's back

## 星数曲线

```mermaid
xychart-beta
    title "lightseekorg/tokenspeed 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2874 --> 3045
    line [2888, 2914, 2919, 2920, 2924, 2925, 2931, 2930, 2931, 2936, 2941, 2944, 2950, 2958, 2964, 2969, 2971, 2973, 2977, 2982, 2985, 3016, 3029, 3031, 3031]
```

2026-11-08 2,888 → 2026-12-08 3,031（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `444f59125cb9` · [字段定义](../../DATASET.md)*
