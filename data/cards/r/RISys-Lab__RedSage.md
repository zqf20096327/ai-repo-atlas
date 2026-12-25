# RISys-Lab/RedSage

⭐ 76 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/RISys-Lab/RedSage) · [官网](https://risys-lab.github.io/RedSage/) · 组织维护

**可在本地运行的 8B 网络安全领域大模型**

RedSage 是基于 Qwen3-8B 的开源网络安全助手模型，在约 11.8B tokens 的网络安全文本上继续预训练，并在 266K 多轮对话上微调；README 称其在网络安全基准与 Open LLM Leaderboard 上相比基线 8B 模型分别提升至多 5.59 与 5.05 分。提供 Base/Ins/DPO/CFW 四个模型变体与四个配套数据集，支持 transformers 推理和 vLLM 部署 OpenAI 兼容 API。训练配置尚未发布，模型仅限研究与教育用途，包含攻击性安全知识，需遵守当地法律。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Base/Ins/DPO/CFW 四个 Qwen3-8B 模型变体
- 配套 CFW/Seed/Dump/Conv 四个数据集与 RedSage-MCQ 等基准
- vLLM 部署 OpenAI 兼容 API，支持多 GPU serving
- 基于 lighteval 的基准评测脚本与评测指南

## 适用场景

- 在本地硬件上运行网络安全问答助手，安全数据不出本地环境
- 部署为 OpenAI 兼容 API 供安全团队调用
- 在网络安全任务基准上评测 8B 模型
- 基于 Base 模型做领域适配与进一步微调

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L43: RedSage is an open-source, 8B cybersecurity assistant that you can run on your own hardware, so sensitive security 
> L45: It is pretrained on **11.8B tokens** of cybersecurity text and fine-tuned on **266K multi-turn dialogues**. It outp
> L91: pip install vllm

## 星数曲线

```mermaid
xychart-beta
    title "RISys-Lab/RedSage 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-24", "2026-12-25"]
    y-axis "stars" 68 --> 77
    line [69, 70, 71, 74, 76, 76]
```

2026-11-26 69 → 2026-12-25 76（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `52783c159bb2` · [字段定义](../../DATASET.md)*
