# bubu626/TinySpark

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/bubu626/TinySpark) · [官网](https://github.com/bubu626/TinySpark) · 个人维护 · 中文 README

**给初学者逐行注释 DeepSeek-V3 并从零训练 100M 小模型的教学项目**

对官方 DeepSeek-V3 开源代码做逐行中文注释，流程参考 minimind，用户可在单卡或多卡 GPU（4090 / Tesla T4 上调试过）上执行预训练与 SFT 微调，得到约 100M 参数的小模型，支持增减参数规模。README 附带快速开始流程（克隆、装依赖、下载数据集、训练、转格式、命令行问答）、源码阅读指引，以及 MLA、MoE、MTP 模块的原理讲解和模型创新示例（超参数、Dropout、负载均衡、解码策略）。面向学生及各职业初学者。后续计划含前端界面与评测方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DeepSeek-V3 代码保姆级逐行注释，核心代码为单个独立文件
- 从 0 完成预训练与 SFT，产出约 100M 参数小模型，支持调整规模
- 支持单卡与多卡分布式训练，Linux/Windows，wandb 日志
- 讲解 MLA（naive/absorb）、MoE 无损失负载均衡、MTP 原理

## 适用场景

- 初学者读懂 DeepSeek-V3 的 MLA/MoE/MTP 源码实现
- 在自有 GPU 上从零跑通预训练与 SFT 全流程
- 通过修改超参数与模块做模型结构实验

## 场景标签

`微调` `模型训练` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L13: * **本项目对官方开源的DeepSeek-V3代码进行了保姆级逐行注释，适合学生和任何职业的初学者进行上手进行模型改造。**
> L14: * 本项目从 0 开始，对官方开源的DeepSeek-V3代码进行预训练、微调等，得到约100M参数规模的小模型，支持增加/缩小参数规模。
> L16: * 本项目发布时在一块4090和两块Tesla T4上都经过调试，支持单卡和多卡分布式训练、支持linux和window系统、支持wandb日志记录等。
> L96: ##### 本章节讲解DeepSeek-V3的MLA、MoE、MTP模块实现细节，需要读者已经了解transformer结构。如果你不了解transformer结构，按1.5 源码阅读指引的顺序阅读，每一行都有详细的注释，看到ML

## 星数曲线

```mermaid
xychart-beta
    title "bubu626/TinySpark 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14]
```

2026-12-05 12 → 2026-12-07 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `981de0106952` · [字段定义](../../DATASET.md)*
