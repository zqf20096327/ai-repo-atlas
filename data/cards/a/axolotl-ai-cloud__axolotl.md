# axolotl-ai-cloud/axolotl

⭐ 12,781 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/axolotl-ai-cloud/axolotl) · [官网](https://docs.axolotl.ai) · 组织维护

**开源 LLM 微调/后训练框架：配置化完成训练全流程**

面向需要训练大模型的研究者与工程师，覆盖数据预处理、训练、评估、量化与推理的单一 YAML 配置流水线。支持全量微调、LoRA/QLoRA、偏好优化（DPO/IPO/KTO/ORPO）、RL（GRPO/GDPO）、奖励建模，以及多模态与扩散语言模型训练。分布式方面提供 FSDP2、DeepSpeed、Torchrun/Ray 多节点并行。提供 PyPI 包与 Docker 镜像，附面向 AI 编码代理的内置文档（axolotl agent-docs）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 YAML 配置贯穿数据预处理、训练、评估、量化、推理
- 训练方法覆盖 LoRA/QLoRA、DPO/IPO/KTO/ORPO、GRPO/GDPO、QAT 与 FP8/NVFP4
- 支持 VLM 与音频模型的多模态微调，及 FSDP2/DeepSpeed/Torchrun/Ray 分布式训练
- 内置面向 AI 编码代理的文档（axolotl agent-docs），随 pip 包分发

## 适用场景

- 对 Hugging Face Hub 上的开源 LLM 做全量或 LoRA 微调
- 在单机多卡或多节点集群上做分布式后训练
- 训练后导出量化模型供 llama.cpp/Ollama 部署
- 微调视觉-语言或多模态模型

## 场景标签

`微调` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  A Free and Open Source LLM Fine-tuning Framework
> L86: Axolotl is a free and open-source tool designed to streamline post-training and fine-tuning for the latest large la
> L93: - **Easy Configuration**: Re-use a single YAML configuration file across the full fine-tuning pipeline: dataset pre

## 星数曲线

```mermaid
xychart-beta
    title "axolotl-ai-cloud/axolotl 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 12664 --> 12789
    line [12674, 12682, 12685, 12691, 12700, 12717, 12730, 12735, 12738, 12737, 12743, 12744, 12747, 12751, 12750, 12753, 12754, 12756, 12761, 12763, 12765, 12772, 12774, 12779, 12779]
```

2026-11-08 12,674 → 2026-12-08 12,779（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2c8ad0070cf7` · [字段定义](../../DATASET.md)*
