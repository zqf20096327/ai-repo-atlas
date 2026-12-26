# datamllab/OpenEBFM

⭐ 732 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/datamllab/OpenEBFM) · 组织维护 · 中文 README

**训练与扩展能量基础模型的开源代码库**

训练能量基础模型（EBFM）的完整代码库：提供 climbmix、dclm、fineweb、owt 语料的下载与分词脚本，预训练与 SFT 训练流程，BPB/QA 评估，以及基于 SFT 模型的浏览器聊天 Demo。用 TARGET_TOTAL_TOKENS 控制训练预算，发布 160M/520M/1B 预训练权重至 Hugging Face，并给出验证 BPB 与零样本准确率随模型规模和 token 数变化的 scaling law 实验。安装用 uv 管理，附技术报告与引用条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预训练+SFT+BPB/QA 评估的完整训练管线
- 发布 160M、520M、1B 预训练 checkpoint（DCLM/FineWeb/ClimbMix）与 SFT 聊天模型
- 验证 BPB 最优 checkpoint 自动导出与恢复训练时的分数保留机制
- 提供模型规模与训练 token 的 scaling law 实验结果

## 适用场景

- 训练自己的能量基础语言模型
- 复现 scaling law 实验并做 BPB/QA 评估
- 下载预训练权重跑浏览器聊天 Demo

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L7:  Open-source code for training and scaling Energy-based Foundation Models
> L43: TARGET_TOTAL_TOKENS=100000000 bash runs/train.sh
> L49: Zero-shot accuracy scales with model size across ClimbMix, DCLM, and FineWeb,

## 星数曲线

```mermaid
xychart-beta
    title "datamllab/OpenEBFM 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 426 --> 759
    line [453, 463, 472, 479, 496, 506, 520, 531, 540, 547, 560, 583, 591, 598, 602, 615, 631, 640, 650, 659, 669, 678, 692, 703, 712, 719, 732]
```

2026-11-27 453 → 2026-12-26 732（+279）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `979aadc43064` · [字段定义](../../DATASET.md)*
