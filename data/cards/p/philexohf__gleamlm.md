# philexohf/gleamlm

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/philexohf/gleamlm) · 个人维护 · 中文 README

**给 LLM 工程师的全栈训练平台：手写轨与工业轨逐层对照**

从零实现的 LLM 工程实践项目，覆盖数据管道、BBPE 分词器、Decoder-only 模型架构、预训练（SFT/DPO/PPO/GRPO/OPD、LoRA）到推理部署全流程。双轨设计：手写轨用 PyTorch 从零实现核心算法，工业轨对接 Megatron/TRL/PEFT/DeepSpeed，两轨消费同一份 .bin/.idx 数据可逐层对照。带浏览器可视化训练控制台与 OpenAI 兼容推理 API。面向想理解原理并进入工业团队的大模型训练工程师；官方标注 MoE/Mamba 等为教学实现且多卡全量训练尚未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双轨设计：手写 PyTorch 实现与 Megatron/TRL/PEFT/DeepSpeed 工业轨消费同一份数据逐层对照
- 最低单卡 12GB 消费级显卡即可完整训练 Nano/Lite 模型
- 覆盖 SFT/DPO/PPO/GRPO/OPD 后训练全流程与 BBPE 分词器从零训练
- WebUI 可视化控制台：任务卡启动训练、实时 loss/lr 曲线、加载 checkpoint 直接对话

## 适用场景

- 在单张 12GB 消费级显卡上完整走一遍预训练到后训练的链路
- 对照手写实现与工业框架来理解 GQA/RoPE/LoRA 等技术细节
- 训练出现 loss spike 或梯度异常时定位原因
- 为团队协作提前熟悉 Megatron/TRL/vLLM 工具链

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: GleamLM 是一套从零实现的 LLM 工程实践项目，覆盖数据管道、BBPE 分词器、模型架构、预训练与后训练，以及推理服务全流程。平台采用双轨设计，手写轨基于 PyTorch 从零实现核心算法，工业轨兼容 Hugging Fac
> L18: GleamLM 面向大语言模型预训练与后训练工程师，目标是理解原理和工业实战。
> L34: 项目采用**双轨设计**：

## 星数曲线

```mermaid
xychart-beta
    title "philexohf/gleamlm 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-16", "2026-12-30", "2027-01-02"]
    y-axis "stars" 65 --> 69
    line [67, 66, 67, 68, 68]
```

2026-12-04 67 → 2027-01-02 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `157965cf3db3` · [字段定义](../../DATASET.md)*
