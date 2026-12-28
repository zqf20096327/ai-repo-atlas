# shinbunbun/llama-cpp-p100-patches

⭐ 74 · Nix · MIT · 推送 2026-12-27 · [GitHub](https://github.com/shinbunbun/llama-cpp-p100-patches) · 个人维护

**面向 Tesla P100 的 llama.cpp CUDA 性能补丁集（63 个）**

针对 llama.cpp 的 63 个性能补丁，在 Tesla P100（GP100、sm_60）上开发并测量。其中 11 个限定 Pascal 世代硬件，51 个不限硬件（kernel 融合、索引运算修正、调度器补丁、共享内存查找表等），另有模型兼容 backport 与 parser 修复各 1 个。每个补丁附带测量数据，多数通过环境变量控制默认关闭；补丁集随上游多次 rebase（v0.2.0 至 v1.1.0），并通过 nix 构建提供 sm60 构建目标。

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

- 63 个补丁，其中 51 个不限硬件范围（kernel 融合、调度器、sampler 路径等）
- 每个补丁附实测数据，docs/patches.md 按作用域分组
- 多数补丁默认关闭，通过环境变量逐个启用
- 随上游 v0.2.0–v1.1.0 多次 rebase 并附非回归测量

## 适用场景

- 在 Tesla P100 上运行 llama.cpp 时获得更高的解码与 prefill 吞吐
- 为无 DP4A 的 Pascal GPU 利用 HFMA2 的量化矩阵乘路径
- 长上下文（262k token）MoE 模型的推理调优

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: 63 performance patches for llama.cpp,
> L14: GP100 is the reason this exists. Alone among Pascal chips it has no DP4A and
> L19: **But only 11 of the 63 are gated to Pascal-era hardware.** One more changes an

## 星数曲线

```mermaid
xychart-beta
    title "shinbunbun/llama-cpp-p100-patches 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-28"]
    y-axis "stars" 67 --> 75
    line [68, 69, 68, 69, 70, 71, 72, 73, 74, 74]
```

2026-11-29 68 → 2026-12-28 74（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `094c4da23442` · [字段定义](../../DATASET.md)*
