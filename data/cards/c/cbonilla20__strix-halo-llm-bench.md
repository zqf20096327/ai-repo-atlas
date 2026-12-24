# cbonilla20/strix-halo-llm-bench

⭐ 3 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/cbonilla20/strix-halo-llm-bench) · 个人维护

**AMD Strix Halo 本地 LLM 基准数据集：带完整溯源的实测数据仓库**

面向 AMD Strix Halo（Ryzen AI Max 系列）机器的本地 LLM 基准数据仓库，数据来自一台 96 GB Ryzen AI Max+ 395 实验机，并接受其他内存规格 Strix Halo 机器的社区提交。测量内容包括 prompt processing 与 token 生成、最长 32K+ 的上下文扩展、ROCm 与 Vulkan 后端及 llama.cpp 构建对比、投机解码接受率，以及 56 项质量套件与困惑度。每次运行附带 setup 与硬件 epoch 溯源记录，数据以 CSV/JSON 文件发布（CC BY 4.0），图表可用脚本重绘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ROCm vs Vulkan、llama.cpp 构建与 PR 分支的系统对比
- 投机解码（MTP/EAGLE3/DFlash/草稿模型）与实际接受率测量
- 56 项自动评分质量套件（数学/逻辑/指令/代码/工具调用/长文检索）
- 每条运行的完整溯源：模型文件、构建提交、后端版本、服务器参数

## 适用场景

- 选型前查询某模型在 Strix Halo 上的解码速度与上下文表现
- 下载 CSV 数据自行分析不同量化与后端的性能差异
- 提交自己 Strix Halo 机器的社区基准结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: Local LLM benchmarks for **AMD Strix Halo** (Ryzen AI Max series, any memory size), published with full provenance.
> L12: The goal is to go beyond cold `tok/s` numbers and measure what matters for daily workflows, especially **coding age
> L134: 1. **One pipeline, one format.** Every raw harness output (llama-bench, server speed/depth harnesses, quality suit

## 星数曲线

```mermaid
xychart-beta
    title "cbonilla20/strix-halo-llm-bench 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `97b870bdb4ce` · [字段定义](../../DATASET.md)*
