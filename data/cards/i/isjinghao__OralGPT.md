# isjinghao/OralGPT

⭐ 115 · Python · 推送 2026-12-14 · [GitHub](https://github.com/isjinghao/OralGPT) · [官网](https://arxiv.org/abs/2509.09254) · 组织维护 · 中文 README

**面向数字牙科的牙科 AI 模型族与基准集合**

OralGPT Family 汇总了牙科多模态大模型、检测器与评测基准：覆盖全景 X 光分析（OralGPT）、多模态牙科理解（OralGPT-Omni）、经强化学习使用视觉工具的变体（OralGPT-Plus）、五模态开放词汇检测（OralDetect）等模型，权重发布在 Hugging Face；配套 MMOral-OPG-Bench、OralQA-ZH 等临床评测集及 MMOral-Bench-EvalKit 评测工具。面向研究者提供论文与基准，面向开发者提供训练与评测入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型族覆盖全景 X 光、口内照片/视频、组织病理等多模态输入
- 权重在 Hugging Face 发布，仓库含训练与评测入口
- MMOral-OPG-Bench 评测支持接入 VLMEvalKit
- OralDetect 提供 oraldetect-finetune agent skill，一条提示完成微调到 HTML 报告的流程

## 适用场景

- 评估自有多模态模型在牙科影像理解任务上的表现
- 基于发布权重做牙科影像描述、问答或检测的推理
- 用自己的牙科数据微调开放词汇检测模型

## 场景标签

`模型评测` `多模态` `微调` `目标检测` · 领域:评测与运维

## 证据(README 行号)

> L39: **OralGPT** is a family of dental AI **models** and **benchmarks** for digital dentistry, covering multimodal large
> L74: |**OralGPT**|Dental MLLM for panoramic X-ray analysis, with chain-of-thought diagnostic reasoning|NeurIPS 2025|MMOr
> L106: |MMOral-Bench-EvalKit|Evaluation toolkit for MMOral-OPG-Bench, MMOral-Omni-Bench, and newer splits|

## 星数曲线

```mermaid
xychart-beta
    title "isjinghao/OralGPT 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-19", "2026-11-25", "2026-12-05", "2026-12-12", "2026-12-14"]
    y-axis "stars" 109 --> 116
    line [110, 111, 113, 114, 115, 115]
```

2026-11-15 110 → 2026-12-14 115（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1fbcd7d87b4f` · [字段定义](../../DATASET.md)*
