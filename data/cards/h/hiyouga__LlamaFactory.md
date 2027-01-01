# hiyouga/LlamaFactory

⭐ 76,760 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/hiyouga/LlamaFactory) · [官网](https://llamafactory.readthedocs.io) · 组织维护 · 中文 README

**微调 100+ 大模型与多模态模型的低代码训练框架**

以 CLI 与 Web UI 两种方式对 100+ 大语言模型和多模态模型进行统一微调的开源框架，覆盖预训练、监督微调、奖励建模、PPO/DPO/KTO/ORPO/SimPO 等训练方法，支持 16 位全量微调、冻结微调、LoRA 与多比特 QLoRA，内置实验监控（LlamaBoard/TensorBoard/Wandb 等），并提供 OpenAI 风格 API、Gradio UI 与基于 vLLM/SGLang worker 的推理。README 给出 Python 依赖表、显存估算表及 Colab/PAI-DSW/AMD GPU Cloud 等云端训练入口，并有 ACL 2024 论文引用。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 8.0 天,年发版 2,283 位贡献者
- 涨星:近 1 天 **+32**(自 20261016 起算)
- 安装:pypi 包 `requirements` 月下载无数据
- 平台:WINDOWS / MACOS / LINUX / WEB · 协议:OLLAMA

## 能力要点

- 支持 100+ LLM/VLM 的微调，含 Day-0 级新模型适配清单
- 覆盖 PPO/DPO/KTO/ORPO/SimPO 等训练方法与 LoRA/QLoRA 等资源扩展方式
- 零代码 CLI 与 Web UI 两种使用方式
- 提供 OpenAI 风格 API、Gradio UI、vLLM/SGLang worker 推理

## 适用场景

- 在没有训练代码的情况下对开源大模型做指令微调
- 用 LoRA/QLoRA 在有限显存下训练 7B–70B 模型
- 对视觉/音频多模态模型做多模态监督微调
- 微调后通过 OpenAI 风格 API 部署推理服务

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L36: ### Easily fine-tune 100+ large language models with zero-code CLI and Web UI
> L70: - **Integrated methods**: (Continuous) pre-training, (multimodal) supervised fine-tuning, reward modeling, PPO, DPO

## 星数曲线

```mermaid
xychart-beta
    title "hiyouga/LlamaFactory 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 76316 --> 76800
    line [76356, 76383, 76404, 76415, 76419, 76443, 76478, 76492, 76511, 76533, 76553, 76577, 76584, 76602, 76612, 76624, 76636, 76657, 76673, 76692, 76704, 76709, 76712, 76726, 76748, 76756, 76760]
```

2026-12-03 76,356 → 2027-01-01 76,760（+404）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `536baa63042c` · [字段定义](../../DATASET.md)*
