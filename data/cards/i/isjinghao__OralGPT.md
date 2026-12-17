# isjinghao/OralGPT

⭐ 115 · Python · 推送 2026-12-14 · [GitHub](https://github.com/isjinghao/OralGPT) · [官网](https://arxiv.org/abs/2509.09254) · 组织维护

**牙科 AI 模型与基准系列：口腔影像分析与临床评估**

OralGPT Family 汇总面向数字牙科的模型与基准：全景 X 光分析 MLLM、覆盖口内照片/视频/影像/病理的多模态模型、强化学习视觉工具调用模型、开放词表检测器、菌斑检测与报告生成等，配套 MMOral-OPG-Bench 等临床评测集与评估工具包 MMOral-Bench-EvalKit。面向研究者提供论文、基准与评估入口，面向开发者提供训练/评估代码与 Hugging Face 权重；部分子项目标注 Coming/Ongoing，PlaqueSAM 独立成仓。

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

- 系列覆盖全景 X 光、口内照片/视频、CBCT/MRI 等多种口腔影像与文本问答
- MMOral-OPG-Bench、OralDetect-Bench、OralQA-ZH 等基准，条目经临床牙医审核
- 权重发布于 Hugging Face，仓库内含训练与评估入口
- 提供 oraldetect-finetune agent skill，一条提示词完成微调全流程

## 适用场景

- 评估多模态大模型在口腔 X 光理解任务上的表现
- 对牙科影像做检测、描述或诊断推理研究
- 用自己的牙科数据微调开放词表检测模型

## 场景标签

`模型评测` `多模态` `微调` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L39: **OralGPT** is a family of dental AI **models** and **benchmarks** for digital dentistry, covering multimodal large
> L74: |**OralGPT**|Dental MLLM for panoramic X-ray analysis, with chain-of-thought diagnostic reasoning|NeurIPS 2025|MMOr

## 星数曲线

```mermaid
xychart-beta
    title "isjinghao/OralGPT 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-25", "2026-12-05", "2026-12-12", "2026-12-17"]
    y-axis "stars" 109 --> 116
    line [110, 111, 113, 114, 115, 115]
```

2026-11-18 110 → 2026-12-17 115（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0cc34b8e2a1d` · [字段定义](../../DATASET.md)*
