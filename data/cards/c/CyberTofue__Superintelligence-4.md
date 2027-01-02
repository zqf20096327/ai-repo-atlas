# CyberTofue/Superintelligence-4

⭐ 8 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/CyberTofue/Superintelligence-4) · 个人维护

**1.2B 参数开源推理语言模型的完整训练与导出代码库**

提供名为 Superintelligence 4 的 1.20B 参数 decoder-only transformer 模型的训练全流程代码：预训练（1T tokens）、YaRN 长上下文扩展至 128K、CoT 与工具调用 SFT、基于 Qwen3-32B 教师的反向 KL 在线蒸馏、以及 SAPO/Dr. GRPO/DAPO 推理 RL。架构含 mHC 残差扩展、GQA、滑动窗口混合注意力与 MTP 预训练头。推理侧导出 Hugging Face 格式，提供 vLLM 服务命令与 OpenAI Responses/Chat Completions 兼容的聊天模板，支持 none/low/medium/high 推理强度控制。面向需要自行训练或部署小尺寸推理模型的开发者；训练需 GPU，商用需核查上游数据集许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预训练→长上下文扩展→SFT→蒸馏→RL 五阶段流水线，单卡或 torchrun 多卡运行
- 128K 上下文（YaRN 扩展）与原生 <think>/<tool_call> token、Hermes/Qwen3 风格函数调用
- 导出 Hugging Face 格式并提供 vLLM /v1/responses 推理与工具调用服务命令
- 推理强度四档（none/low/medium/high）经系统提示词在推理时控制

## 适用场景

- 从零复现或修改一个 1.2B 推理模型的完整训练流程
- 用 vLLM 部署支持工具调用与推理块的本地模型服务
- 在自己的数据上做长上下文扩展或 CoT 蒸馏实验

## 场景标签

`模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14:  Superintelligence 4 is the flagship model in the Superintelligence ecosystem, with each model designed to reach th
> L33: 1. **Pretraining**: 1T tokens (`1,048,576` tokens/step) at `16K` context across a 70/30 two-phase curriculum of gen
> L50: Superintelligence 4 supports native function calling and the **OpenAI Responses API (`/v1/responses`)** as well as 

## 星数曲线

```mermaid
xychart-beta
    title "CyberTofue/Superintelligence-4 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 9
    line [4, 6, 7, 8, 8]
```

2026-12-28 4 → 2027-01-02 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `82f95ae058ce` · [字段定义](../../DATASET.md)*
