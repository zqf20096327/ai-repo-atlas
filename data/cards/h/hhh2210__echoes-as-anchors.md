# hhh2210/echoes-as-anchors

⭐ 43 · Python · MIT · 推送 2026-10-28 · [GitHub](https://github.com/hhh2210/echoes-as-anchors) · [官网](https://hhh2210.github.io/projects/echoes-as-anchors/) · 个人维护

**ICLR 2026 论文代码：研究推理模型复述问题的机制**

论文《Echoes as Anchors》的源码仓库，研究大型推理模型在链式思考中重复/改述用户问题的 Echo of Prompt 行为。提供三个组件：echo-distilled 监督微调（ED-SFT）数据准备脚本、免训练的推理时 echoic prompting 两阶段生成策略、以及 MLP probe 与注意力/概率分析工具。面向 LLM 推理研究方向的研究者，基于 GSM8K、MATH、AIME24 等基准复现论文结果。分析部分仅覆盖单一模型（DeepSeek-R1-Distill-Llama-8B）与单一基准，探测器存在约 9% 的判定误差。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ED-SFT 数据准备：借助教师模型生成以复述开头的 CoT 蒸馏数据
- Echoic Prompting：免训练的推理时干预，将问题重新注入思考轨迹
- MLP probe 检测思考过程中的重复模式（测试准确率 0.912）
- Echo Likelihood Gap 计算与注意力模式分析工具链

## 适用场景

- 复现论文中关于问题复述行为的因果干预实验
- 在自有推理模型上探测 echo 行为与推理正确性的关联
- 为 SFT 训练准备带 echo-then-reason 开头的推理数据

## 场景标签

`微调` `模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: This repository contains the source code for the ICLR 2026 paper **"Echoes as Anchors: Probabilistic Costs and Atten
> L24: The repository provides code for three linked components: **echo-distilled supervised fine-tuning (ED-SFT)**, **ech
> L51: The codebase includes implementations for:

## 星数曲线

```mermaid
xychart-beta
    title "hhh2210/echoes-as-anchors 星数(近 4 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-12-02", "2026-12-04"]
    y-axis "stars" 42 --> 46
    line [45, 44, 43, 43]
```

2026-11-01 45 → 2026-12-04 43（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `8e34887db15f` · [字段定义](../../DATASET.md)*
