# shinbunbun/llama-cpp-p100-patches

⭐ 74 · Nix · MIT · 推送 2026-12-29 · [GitHub](https://github.com/shinbunbun/llama-cpp-p100-patches) · 个人维护

**面向 Tesla P100 的 llama.cpp 性能补丁集**

为 llama.cpp 提供的 55 个性能补丁，在 Tesla P100（GP100，sm_60）上开发并测量，其中多数补丁不限于 Pascal 架构硬件：包括内核融合、索引运算修复、采样器路径、调度器补丁与共享内存查找表等；另含一个修复上游内核无法在该卡启动的补丁（75）。每个补丁附测量数据，长上下文 MoE 场景补丁 32–47 默认通过环境变量关闭。通过 nix 构建安装，文档按 scope 标签分组。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 个补丁，仅 11 个限定 Pascal 时代硬件，其余不限定硬件范围
- 补丁 32–47 面向 262k 上下文的稀疏注意力 MoE，默认经环境变量关闭
- 每个补丁附测量数据，docs/patches.md 按 scope 标签分组
- 多个补丁集版本的重基测量与非回归检查记录

## 适用场景

- 在 Tesla P100 上运行 llama.cpp 并提升解码吞吐
- 研究 llama.cpp CUDA 内核的融合与调度优化手段
- 复现长上下文 MoE 推理的 prefill/decode 测量数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: 55 performance patches for llama.cpp,
> L4: developed and measured on a **Tesla P100 (GP100, sm_60)**, and one that is not
> L14: has full-rate HFMA2 — so llama.cpp's quantized matmul paths fall back to

## 星数曲线

```mermaid
xychart-beta
    title "shinbunbun/llama-cpp-p100-patches 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-30"]
    y-axis "stars" 67 --> 75
    line [69, 68, 69, 70, 71, 72, 73, 74, 74]
```

2026-12-01 69 → 2026-12-30 74（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4062a1dd911f` · [字段定义](../../DATASET.md)*
