# shinbunbun/llama-cpp-p100-patches

⭐ 74 · Nix · MIT · 推送 2026-12-09 · [GitHub](https://github.com/shinbunbun/llama-cpp-p100-patches) · 个人维护

**为 Tesla P100 优化的 51 个 llama.cpp 性能补丁集**

针对 llama.cpp 的补丁集合：51 个性能补丁在 Tesla P100（GP100, sm_60）上开发并测量，其中仅 7 个限定于 Pascal 时代硬件，其余 43 个不限定硬件范围（kernel 融合、索引算术修复、调度器补丁等），另含 1 个允许新版基座加载新模型的后移植补丁和 1 个解析器修复。部分补丁默认关闭、通过环境变量启用；每个补丁附有测量数据，README 给出 stock 与 patched 的端到端 decode 吞吐对比及多次 rebase（v0.2.0–v1.1.0）的非回归测量，通过 nix 构建。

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

- 51 个补丁，其中 43 个不限硬件范围，7 个限定 Pascal 时代硬件
- 针对无 DP4A、全速率 HFMA2 的 GP100 利用 sm60 补丁路径
- 每个补丁附带测量数据，含被否决的备选方案记录
- 支持 MTP 投机解码与 262,144 token 上下文配置的测量

## 适用场景

- 在 Tesla P100 上运行 llama.cpp 并提升推理吞吐
- 为无 DP4A 的 Pascal GPU 调整量化矩阵乘路径
- 长上下文（40k–210k token）场景下的 decode/prefill 性能调优
- 将其中不限硬件的补丁应用到其他 GPU 环境测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: 51 performance patches for llama.cpp,
> L14: GP100 is the reason this exists. Alone among Pascal chips it has no DP4A and
> L15: has full-rate HFMA2 — so llama.cpp's quantized matmul paths fall back to

## 星数曲线

```mermaid
xychart-beta
    title "shinbunbun/llama-cpp-p100-patches 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 63 --> 75
    line [64, 66, 67, 68, 69, 68, 69, 70, 71, 72, 73, 74, 74]
```

2026-11-20 64 → 2026-12-19 74（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c3628619ffdb` · [字段定义](../../DATASET.md)*
