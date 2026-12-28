# Ri4dH/ramgod

⭐ 9 · C++ · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/Ri4dH/ramgod) · 个人维护

**在 Mac 上以 SSD 流式加载跑超内存的 MoE LLM**

基于 llama.cpp 构建的本地推理加速工具：通过 hook MoE 模型每层的 router 输出，用大块并行 I/O 读取被选专家、对下一层专家做预取（pre-gating，命中率 87–89%）、mlock 锁定高频专家，使超过 RAM 的 MoE GGUF 模型可在 8 GB Apple Silicon Mac 上运行。官方给出 gpt-oss-20b 3.66 tok/s、Qwen3-30B-A3B 3.54 tok/s 的实测数据。限制：仅支持 macOS Apple Silicon，依赖 llama.cpp 内部张量名，测试机型仅一台 8 GB M1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按需从 SSD 并行流式读取专家权重，模型可大于 RAM
- pre-gating 预测下一层专家并预取（87–89% 命中）
- mlock 锁定高频专家，减少每 token 读取量 15–20%
- 提供 bench-fetch 与 A/B 对比基准脚本

## 适用场景

- 在 8 GB Mac 上运行超出内存的 gpt-oss-20b / Qwen3-30B-A3B
- 本地推理时对比 llama.cpp 不同配置的吞吐
- 研究 MoE 专家路由与 I/O 调度（仓库含 traces 与仿真脚本）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6:  built on llama.cpp
> L38: ramgod hooks llama.cpp's per-layer router output (the `ffn_moe_topk` tensor) and, before each layer's experts run:
> L83: - **macOS on Apple Silicon only** for now. It relies on the unified buffer cache, `F_RDADVISE` and Metal.

## 星数曲线

```mermaid
xychart-beta
    title "Ri4dH/ramgod 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-26", "2026-12-28"]
    y-axis "stars" 4 --> 10
    line [5, 6, 7, 8, 9, 9]
```

2026-11-29 5 → 2026-12-28 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9f0800d7dd93` · [字段定义](../../DATASET.md)*
