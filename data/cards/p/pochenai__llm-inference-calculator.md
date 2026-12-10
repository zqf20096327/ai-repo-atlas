# pochenai/llm-inference-calculator

⭐ 33 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/pochenai/llm-inference-calculator) · [官网](https://llm-inference-calculator-delta.vercel.app) · 个人维护 · 中文 README

**给 LLM 推理部署者的静态性能估算计算器**

基于两阶段 Roofline 的静态性能模型：输入模型、GPU、互连与负载参数，估算 VRAM 可行性、TTFT/TPOT/ITL 延迟与吞吐。内置 414 个模型（Dense/MoE）、110+ NVIDIA GPU、5 种 KV cache 变体与 NVLink/PCIe/InfiniBand 互连预设；支持 TP/PP/EP/DP/PD 并行与自动布局求解。全部计算在浏览器端完成，TypeScript 纯函数核心，输出默认为理论峰值，可用效率常数校准。作者声明模型不含 continuous batching 与流水线气泡。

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

- 414 个模型库覆盖 Dense/MoE 与 5 种 KV cache 变体
- TP/PP/EP/DP/PD 分离式并行统一建模与自动布局求解器
- 纯浏览器端运行，零后端，TypeScript 纯函数核心
- 理想值/校准预设切换，含 MFU 与带宽效率常数

## 适用场景

- 部署前估算某模型在给定 GPU 数量下能否装得下
- 对比不同并行布局下的延迟与吞吐
- 校准效率常数后近似实际推理性能

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A static performance model for LLM inference: given (model, GPU, interconnect, workload), instantly answer VRAM fe
> L31: **Full parallelism support + automatic solver:**
> L39: - All computation runs client-side, TypeScript pure-function core decoupled from UI

## 星数曲线

```mermaid
xychart-beta
    title "pochenai/llm-inference-calculator 星数(近 10 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-19", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10"]
    y-axis "stars" 22 --> 34
    line [23, 24, 25, 26, 27, 28, 29, 31, 32, 33]
```

2026-11-11 23 → 2026-12-10 33（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2524d5ea633f` · [字段定义](../../DATASET.md)*
