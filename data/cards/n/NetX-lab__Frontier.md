# NetX-lab/Frontier

⭐ 198 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/NetX-lab/Frontier) · 组织维护

**面向研究者的 LLM 推理服务离散事件模拟器**

Frontier 是一个 LLM serving 的离散事件模拟器，在 CPU 上追踪请求从到达、调度、GPU 执行、KV cache 传输到 token 交付的全过程，用于在部署到 GPU 集群前比较不同服务架构与并行配置的延迟、吞吐和内存表现。支持 co-located、PDD、AFD 三类架构，可按 vLLM 版本建模调度与算子行为，用 Roofline 预测器或实测 profile 做性能预测。模拟仅需 CPU 与 Python 3.10+；采集实测 profile 则需访问目标 GPU。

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

- 模拟 co-located、PDD、PD-AF 三类服务架构的请求全流程
- 按 vLLM 版本（v0.10.2/v0.28.0 等）选择调度与算子 profile
- Roofline 预测器可在无 GPU、无 profile 表条件下估算算子耗时
- 对 vLLM 做端到端准确性测试以校准模拟结果

## 适用场景

- 部署前搜索满足 TTFT 与生成速度 SLA 的架构与并行配置
- 评估异构 GPU 分配在分离式服务下的成本效率
- 验证多轮推理工作负载的有状态调度策略
- 测试 RL rollout 中动态切换并行布局对长尾时长的影响

## 场景标签

 · 领域:LLM 基础设施/推理服务仿真

## 证据(README 行号)

> L22: Frontier is a discrete-event simulator for LLM serving. It tracks requests from arrival through scheduling, GPU exe
> L29: - **Engine behavior.** Select a vLLM version to model its scheduling, CUDA Graph capture sizes, and KV transfer beh
> L31: - **Runtime optimizations.** Study how chunked prefill, prefix caching, speculative decoding, and CUDA Graphs affec

## 星数曲线

```mermaid
xychart-beta
    title "NetX-lab/Frontier 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-27", "2026-12-29"]
    y-axis "stars" 187 --> 199
    line [188, 191, 192, 193, 195, 196, 197, 198, 198]
```

2026-11-30 188 → 2026-12-29 198（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `77b15e33e124` · [字段定义](../../DATASET.md)*
