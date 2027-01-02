# Frevor/think-long-read-once

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Frevor/think-long-read-once) · [官网](https://frevor.github.io/think-long-read-once/) · 组织维护 · 中文 README

**长上下文推理模型注意力稀释研究的论文代码与实验台账**

论文《Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input》的官方代码仓库：提供等长目标锚定对照实验、行级稀释归因与有限 n 高斯 REM 诊断、全层稀疏 KV 手术、最短重放消融、散文迁移与零正则 ShortKV 探针的实现；附带单源 JSON 评估台账、9 个校准头定义与 10 条逐字推理轨迹。CPU 核验仅需 numpy/scipy，GPU 实验用 PyTorch 与 Hugging Face transformers 加载 9 个开源权重模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单源 JSON 台账支撑论文全部表格与图
- CPU 上可核验统计原语、台账与推理轨迹，无需 GPU
- 9 臂因果 KV 替换矩阵与在线稀疏刷新
- 覆盖 Qwen3/Magistral/DeepSeek/Gemma 等 9 个开源检查点

## 适用场景

- 复现论文中等长对照与注意力稀释归因实验
- 在 2WikiMultiHopQA/GraphWalks/MuSiQue 上检验 KV 手术与 ShortKV
- 无需 GPU 快速核验论文统计结果与推理轨迹

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: This repository accompanies the paper Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input
> L116: All paper tables and figures are backed by the single-source JSON ledgers, calibrated retrieval heads, and verbati
> L125: |2WikiMultiHopQA|Tables (`60`--`2,000` facts) & Wikipedia prose (`20`--`320` passages)|Ho et al. (COLING 2020)|

## 星数曲线

```mermaid
xychart-beta
    title "Frevor/think-long-read-once 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8e9e6b52d03d` · [字段定义](../../DATASET.md)*
