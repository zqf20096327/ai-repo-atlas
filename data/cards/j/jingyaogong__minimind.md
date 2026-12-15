# jingyaogong/minimind

⭐ 76,839 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/jingyaogong/minimind) · [官网](https://jingyaogong.github.io/minimind) · 个人维护 · 中文 README

**面向个人学习者的 64M 小型 LLM 从零训练项目**

从 0 用 PyTorch 原生实现训练约 64M 参数语言模型 MiniMind 的全链路开源项目，覆盖 MoE、数据清洗、Pretrain、SFT、LoRA、RLHF-DPO、RLAIF（PPO/GRPO/CISPO）、Tool Use、Agentic RL、自适应思考与蒸馏等阶段，并提供全阶段开源数据集。兼容 transformers/trl/peft 与 llama.cpp、vllm、ollama 等生态，提供 OpenAI 协议服务端与 Streamlit WebUI。基于 Apache 2.0 开源，同时定位为 LLM 入门教程。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 25.6 天,年发版 1,19 位贡献者
- 涨星:近 1 天 **+63**(自 20261016 起算)
- 安装:pypi 包 `streamlit` 月下载 19,368,322
- 平台:WEB · 协议:OPENAI-API / OLLAMA

## 能力要点

- 预训练、SFT、LoRA、DPO、PPO/GRPO/CISPO、蒸馏等全阶段训练代码从 0 原生实现
- 提供开源训练数据集（预训练/SFT/DPO/Agentic RL）
- 兼容 transformers/trl/peft 与 llama.cpp、vllm、ollama 等推理与训练框架
- 提供 OpenAI API 兼容服务端与 Streamlit 聊天 WebUI

## 适用场景

- 在个人 GPU 上低成本复现一个语言模型的完整训练过程
- 学习 LLM 底层结构与训练算法的原生实现
- 基于私有数据集（如医疗）训练迁移的小型模型

## 场景标签

`教程课程` `模型训练` `微调` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L18: * 此开源项目旨在完全从 0 开始，仅用 3 块钱成本与 2 小时训练时间，即可训练出规模约为 64M 的超小语言模型 MiniMind。
> L20: * 项目同时开源了大模型的极简结构与完整训练链路，覆盖 MoE、数据清洗、预训练（Pretrain）、监督微调（SFT）、LoRA、RLHF（DPO）、RLAIF（PPO / GRPO / CISPO）、Tool Use、Agen
> L23: * 这不仅是一个大语言模型全阶段开源复现项目，也是一套面向 LLM 入门与实践的教程。

## 星数曲线

```mermaid
xychart-beta
    title "jingyaogong/minimind 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 64436 --> 77966
    line [65563, 65893, 66484, 66806, 67648, 68091, 68584, 69466, 70905, 71594, 72187, 72536, 72940, 73809, 74619, 75209, 75575, 75657, 75787, 75984, 76322, 76492, 76638, 76740, 76839]
```

2026-11-16 65,563 → 2026-12-15 76,839（+11,276）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `6542827e3ae1` · [字段定义](../../DATASET.md)*
