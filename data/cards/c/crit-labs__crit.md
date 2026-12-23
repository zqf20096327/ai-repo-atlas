# crit-labs/crit

⭐ 59 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/crit-labs/crit) · [官网](https://crit-hub.dev) · 组织维护

**让编码代理构建与优化面向你 GPU 的 LLM 推理引擎的工具包**

crit 为编码代理（如 Claude Code）提供构建推理引擎所需的运行时基础、插件化推理技术、按 GPU/模型调优的内核模板和基于物理极限的评测套件。代理以候选序列组装引擎：每个候选由各插槽（attention、KV cache、drafter 等）的插件构成，经冒烟检查、消融实验与 Eval 测量后迭代。CLI 记录每步：候选按哈希冻结源码、测量指向具体包、成本从代理 transcript 统计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时基础：请求调度、内存预算、tokenizer、safetensors/GGUF 读取、结构化输出与引擎 C ABI
- 推理策略以插件形式复用，消融实验量化每个插件的贡献
- 内核以模板发布并在本机调优（crit kernels sweep），对照 FP64 参考与库基准校验
- crit-eval 测量硬件带宽与矩阵乘极限，给出引擎性能上限对比

## 适用场景

- 为自己的 GPU 和目标 LLM 让编码代理生成定制推理引擎
- 优化已有自研推理引擎的吞吐与首 token 延迟
- 用统一的物理极限评测公平比较多个推理引擎

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: ### Agentic toolkit for building and optimizing high-performance inference engines tailored to your GPU and desired 
> L14: **Your coding agent builds the engine; `crit` gives it the runtime, the techniques, the kernels and the measurement
> L62: A candidate is assembled from plugins, one per slot (attention, KV cache, drafter, ...).

## 星数曲线

```mermaid
xychart-beta
    title "crit-labs/crit 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-22", "2026-12-23"]
    y-axis "stars" 49 --> 60
    line [50, 51, 52, 53, 54, 55, 57, 56, 57, 58, 59, 59]
```

2026-11-24 50 → 2026-12-23 59（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bd921081f95d` · [字段定义](../../DATASET.md)*
