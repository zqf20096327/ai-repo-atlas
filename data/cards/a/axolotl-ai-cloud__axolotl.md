# axolotl-ai-cloud/axolotl

⭐ 12,821 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/axolotl-ai-cloud/axolotl) · [官网](https://docs.axolotl.ai) · 组织维护

**给开发者的开源 LLM 微调与后训练框架**

Axolotl 是一个免费开源的 LLM 后训练与微调工具，支持全量微调、LoRA、QLoRA、量化感知训练、偏好调优（DPO/IPO/KTO/ORPO）、RL（GRPO）与奖励建模等方法，覆盖文本与多模态（视觉/音频）模型。通过单一 YAML 配置文件贯穿数据预处理、训练、评估、量化与推理全流程，提供 FSDP2/DeepSpeed 多卡与多机训练、多种注意力与显存优化，附带 Docker 镜像与 PyPI 包。要求 NVIDIA（Ampere 及更新）或 AMD GPU 与 Python ≥3.12。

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

- 单一 YAML 配置覆盖预处理、训练、评估、量化、推理
- 训练方法涵盖全量微调、LoRA/QLoRA、QAT、DPO/GRPO/RM
- 支持多模态（VLM 与音频模型）与多卡/多机分布式训练
- 内置面向 AI 编码代理的文档（axolotl agent-docs）

## 适用场景

- 在自有 GPU 上微调 Hugging Face Hub 上的开源 LLM
- 用 LoRA/QLoRA 在单卡或多卡环境做后训练
- 微调视觉语言或音频多模态模型
- 将微调后模型导出 GGUF 并量化用于 llama.cpp/Ollama 部署

## 场景标签

`微调` `模型量化` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L86: Axolotl is a free and open-source tool designed to streamline post-training and fine-tuning for the latest large la
> L92: - **Training Methods**: Full fine-tuning, LoRA, QLoRA, GPTQ, QAT (int8/int4/FP8/NVFP4/MXFP4), FP8 mixed-precision t
> L102: - NVIDIA GPU (Ampere or newer for `bf16` and Flash Attention) or AMD GPU

## 星数曲线

```mermaid
xychart-beta
    title "axolotl-ai-cloud/axolotl 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 12740 --> 12828
    line [12747, 12751, 12750, 12753, 12754, 12756, 12761, 12763, 12765, 12772, 12774, 12779, 12781, 12784, 12788, 12787, 12791, 12793, 12795, 12800, 12803, 12807, 12811, 12815, 12821]
```

2026-11-25 12,747 → 2026-12-24 12,821（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d72976445cd8` · [字段定义](../../DATASET.md)*
