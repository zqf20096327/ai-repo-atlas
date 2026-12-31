# NetX-lab/Frontier

⭐ 199 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/NetX-lab/Frontier) · 组织维护

**LLM serving 离散事件模拟器：在 CPU 上预测服务架构性能**

面向 LLM 推理服务的基础设施模拟工具：将请求从到达、调度、GPU 执行、KV cache 传送到 token 交付的过程建模为离散事件，支持 Co-located、PDD、PD-AF 三类服务架构，可按 vLLM 版本模拟其调度与 CUDA Graph 行为，并支持 SGLang 风格调度。Roofline 预测器可从设备峰值速率估算算子耗时，或用实测 profile 训练预测器。模拟在 CPU 上运行，无需 GPU；profiling 需访问目标 GPU。提供 pip 安装与 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 CPU 上比较不同服务架构与并行配置的延迟、吞吐与内存占用
- 按 vLLM 版本（v0.10.2/v0.28.0/step-5-preview）模拟引擎调度与算子 profile
- 支持 dense 与 MoE 模型、chunked prefill、prefix caching、speculative decoding 等优化
- 可选 htsim 通信后端（需编译子模块）与 measured 通信时间模式

## 适用场景

- 在部署到 GPU 集群前搜索满足 SLA 约束的服务架构与并行配置
- 评估异构 GPU 分配下 PDD/AFD 分离式部署的成本效率
- 验证多轮推理与 RL rollout 场景下的调度策略与并行重构

## 场景标签

 · 领域:LLM 基础设施/推理服务仿真

## 证据(README 行号)

> L22: Frontier is a discrete-event simulator for LLM serving. It tracks requests from arrival through scheduling, GPU exe
> L29: - **Engine behavior.** Select a vLLM version to model its scheduling, CUDA Graph capture sizes, and KV transfer beh
> L36: - **Simulation** runs on a CPU with Python 3.10 or later. The Roofline examples need no GPU, profiling tables, or t

## 星数曲线

```mermaid
xychart-beta
    title "NetX-lab/Frontier 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 187 --> 200
    line [188, 191, 192, 193, 195, 196, 197, 198, 199, 199]
```

2026-12-02 188 → 2026-12-31 199（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9c04db1c1892` · [字段定义](../../DATASET.md)*
