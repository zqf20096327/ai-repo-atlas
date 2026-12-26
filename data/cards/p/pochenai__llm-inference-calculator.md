# pochenai/llm-inference-calculator

⭐ 37 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/pochenai/llm-inference-calculator) · [官网](https://llm-inference-calculator-delta.vercel.app) · 个人维护

**LLM 推理性能估算工具：输入模型与 GPU 即算显存与延迟**

基于静态性能模型的 LLM 推理计算器：给定模型、GPU、互联拓扑与负载，输出 VRAM 可行性、TTFT/TPOT/ITL 延迟与吞吐。内置 414 个模型库（Dense/MoE）与 110+ NVIDIA GPU 规格，采用两阶段 Roofline 建模，支持 TP/PP/EP/DP/PD 并行策略并自动枚举布局。纯浏览器端运行，无后端；输出默认为理论峰值，可用效率常数校准。README 明确列出简化假设（不建模 continuous batching、流水线气泡等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 414 个模型与 110+ NVIDIA GPU 规格库
- 5 种 KV cache 变体（MHA/GQA、MLA、Linear Attention、SSM/Mamba、Sliding Window）
- TP/PP/EP/DP/PD 分离式并行建模与自动布局求解
- 纯客户端运行，支持批量扫描图表与 URL 分享

## 适用场景

- 部署前估算某模型在指定 GPU 数量下的显存可行性
- 比较不同并行策略与量化方案的延迟吞吐
- 为论文或方案设计引用推理性能估算结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A static performance model for LLM inference: given (model, GPU, interconnect, workload), instantly answer VRAM fe
> L31: **Full parallelism support + automatic solver:**
> L39: - All computation runs client-side, TypeScript pure-function core decoupled from UI

## 星数曲线

```mermaid
xychart-beta
    title "pochenai/llm-inference-calculator 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 27 --> 38
    line [28, 29, 31, 32, 33, 34, 35, 37, 37]
```

2026-11-27 28 → 2026-12-26 37（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `578b8949ce1b` · [字段定义](../../DATASET.md)*
