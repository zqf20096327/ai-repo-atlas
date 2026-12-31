# pochenai/llm-inference-calculator

⭐ 38 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/pochenai/llm-inference-calculator) · [官网](https://llm-inference-calculator-delta.vercel.app) · 个人维护

**浏览器端 LLM 推理性能估算器：查 VRAM、延迟与吞吐**

一个基于静态性能模型的 LLM 推理计算器：输入模型、GPU、互连与负载，输出 VRAM 可行性、TTFT/TPOT/ITL 延迟与吞吐。内置 436 个模型（Dense/MoE，6 个参数量级）、110+ NVIDIA GPU、5 种 KV cache 变体与 NVLink/PCIe/InfiniBand 互连预设；采用两阶段 Roofline 建模，支持 TP/PP/EP/DP/PD 并行与自动布局求解。全部计算在浏览器端完成，TypeScript 纯函数核心，可引用校准常数修正理想值。限制：单批次、均匀量化、不建模 pipeline bubble。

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

- 436 个模型与 110+ NVIDIA GPU 的内置库，5 种 KV cache 变体
- 两阶段 Roofline 模型统一 VRAM/带宽/算力/通信四轴
- TP/PP/EP/DP/PD 并行建模与自动布局求解器
- 纯浏览器端运行，无后端，结果可生成分享 URL

## 适用场景

- 部署前估算某模型在指定 GPU 数量下的显存是否可行
- 对比不同并行策略下的推理延迟与吞吐
- 科研写作中引用静态性能模型做容量规划

## 场景标签

 · 领域:LLM 基础设施/性能估算工具

## 证据(README 行号)

> L3: **A static performance model for LLM inference: given (model, GPU, interconnect, workload), instantly answer VRAM fe
> L39: - All computation runs client-side, TypeScript pure-function core decoupled from UI

## 星数曲线

```mermaid
xychart-beta
    title "pochenai/llm-inference-calculator 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 27 --> 39
    line [28, 29, 31, 32, 33, 34, 35, 37, 38, 38]
```

2026-12-02 28 → 2026-12-31 38（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0fcfd0189c76` · [字段定义](../../DATASET.md)*
