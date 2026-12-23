# philexohf/gleamlm

⭐ 67 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/philexohf/gleamlm) · 个人维护 · 中文 README

**从零实现的大语言模型全栈训练平台，学习与实战 LLM 工程链路**

覆盖数据管道、BBPE 分词器、Decoder-only 模型架构、预训练（DDP/BF16 AMP/WSD 调度/断点续训）、后训练（SFT/DPO/PPO/GRPO/OPD、LoRA）、量化与推理部署的双轨 LLM 工程项目。手写轨用 PyTorch 从零实现核心算法，工业轨对接 Megatron、TRL、PEFT、DeepSpeed，两轨消费同一份数据可逐层对照；另带浏览器训练控制台、OpenAI 兼容 API 服务与 lm-evaluation-harness 评测。面向 LLM 预训练与后训练工程师；注意 FSDP/DeepSpeed 仅冒烟验证，多卡全量训练未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手写轨/工业轨双轨设计，消费同一份数据逐层对照
- SFT、DPO、PPO、GRPO、OPD 与 LoRA 后训练全流程
- Nano ~40M 模型单卡 12GB 显存即可完整训练
- WebUI 可视化训练控制台与 OpenAI 兼容推理服务

## 适用场景

- 从数据清洗到预训练、对齐、部署走通完整 LLM 训练链路
- 在消费级显卡上复现小规模模型预训练与后训练实验
- 对照手写实现与 Megatron/TRL 工业实现来理解算法细节
- 用 WebUI 起训实验并加载 checkpoint 对话调试

## 场景标签

`模型训练` `微调` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # GleamLM —— 大语言模型全栈训练平台
> L3: GleamLM 是一套从零实现的 LLM 工程实践项目，覆盖数据管道、BBPE 分词器、模型架构、预训练与后训练，以及推理服务全流程。平台采用双轨设计，手写轨基于 PyTorch 从零实现核心算法，工业轨兼容 Hugging Fac
> L18: GleamLM 面向大语言模型预训练与后训练工程师，目标是理解原理和工业实战。

## 星数曲线

```mermaid
xychart-beta
    title "philexohf/gleamlm 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-13", "2026-12-16", "2026-12-23"]
    y-axis "stars" 65 --> 68
    line [67, 66, 67, 67]
```

2026-11-24 67 → 2026-12-23 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3717fb614cd7` · [字段定义](../../DATASET.md)*
