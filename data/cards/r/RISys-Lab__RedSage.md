# RISys-Lab/RedSage

⭐ 74 · Python · 推送 2026-12-01 · [GitHub](https://github.com/RISys-Lab/RedSage) · [官网](https://risys-lab.github.io/RedSage/) · 组织维护

**网络安全领域 8B 开源助手模型，可本地私有化部署**

ICLR 2026 论文的官方仓库，发布 RedSage 系列 8B 模型（基于 Qwen3-8B，含 Base/Ins/DPO 三个阶段变体）、配套数据集与评测套件。模型在 11.8B token 的网络安全语料 CyberFineWeb 上做持续预训练，并用 266,000 条多轮对话做后训练；提供 Transformers 推理示例与 vLLM 部署指南，评测基于 lighteval 实现。训练部分（Axolotl 配置、硬件要求）尚未发布，部分清单项仍在进行中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发布 Base/Ins/DPO 三档 8B 模型权重及模型卡（Hugging Face）
- 配套发布 CFW/Seed/Conv 三个数据集与数据生成代码
- RedSage-Bench 评测套件：30K+ MCQ 与 240 道开放题，LLM-as-judge 评分
- 提供 vLLM OpenAI 兼容 API 部署指南

## 适用场景

- 本地私有化部署安全助手，分析威胁与漏洞管理流程
- 在安全基准上复现并评测 8B 模型表现
- 基于发布的语料与对话数据继续训练领域模型

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L64: **RedSage** is an open-source, 8B-scale cybersecurity assistant engineered to tackle complex security workflows wit
> L8: **Official repository for "RedSage: A Cybersecurity Generalist LLM" (ICLR 2026).**

## 星数曲线

```mermaid
xychart-beta
    title "RISys-Lab/RedSage 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 66 --> 75
    line [67, 68, 69, 70, 71, 74, 74]
```

2026-11-13 67 → 2026-12-12 74（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7000e634c4cc` · [字段定义](../../DATASET.md)*
