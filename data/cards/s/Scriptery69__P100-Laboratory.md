# Scriptery69/P100-Laboratory

⭐ 11 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Scriptery69/P100-Laboratory) · 个人维护

**在 4 张 Tesla P100 上运行现代 MoE 大模型的实验记录**

一台工作站的实验日志：记录在四张 2016 年 Tesla P100（sm_60，无张量核心/无 BF16/无 FP8）上运行最开源 MoE 模型的过程，涵盖测速结果、质量评测（AIME/GPQA/MMLU）、对 llama.cpp 等开源引擎的补丁（统一 diff）、基准工具与失败实验记录。模型权重、二进制与机器特定文件不包含；面向持有同类旧硬件、想复现的读者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供针对 llama.cpp、Scream-P100、Project Maya 等引擎的统一 diff 补丁
- 包含 11 项自动判分的评测电池与隐藏测试工具
- 记录每个失败实验及原因（negative-results.md）
- 给出 sm_60 构建配方与生产配置档案

## 适用场景

- 手头有 Tesla P100 想跑大型 MoE 模型时参考配置与补丁
- 复现 Pascal 架构上的推理优化（MTP、sFNX 切分、dp4a 魔数转换）
- 了解不同引擎在同一硬件上的实测速度与被否原因

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L17: - the **patches** we wrote on top of the open-source engines (llama.cpp, the Strata/sFNX split engine via Scream-P1
> L9: P100 Laboratory is a one-workstation research log. It covers what it takes to make 2025–2026 frontier-class open mod

## 星数曲线

```mermaid
xychart-beta
    title "Scriptery69/P100-Laboratory 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 12
    line [3, 6, 10, 11, 11]
```

2026-12-12 3 → 2026-12-25 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1389da3b566b` · [字段定义](../../DATASET.md)*
