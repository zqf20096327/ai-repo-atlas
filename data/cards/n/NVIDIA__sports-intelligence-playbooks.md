# NVIDIA/sports-intelligence-playbooks

⭐ 100 · Python · Apache-2.0 · 推送 2026-11-03 · [GitHub](https://github.com/NVIDIA/sports-intelligence-playbooks) · [官网](https://nvidia.github.io/sports-intelligence-playbooks/latest/) · 组织维护

**基于 NVIDIA AI 栈的体育视频多模态模型训练与推理手册**

面向体育智能场景的多模态（视频+音频）模型工作流套件：覆盖数据标注、QA/MCQ 数据准备、SFT/LoRA 微调、推理与评测（按类 MCQ 加 LLM-judge）全流程，提供 NeMo AutoModel 与 Megatron-Bridge 两套可互换的训练栈，支持本地 GPU 与 Slurm 两种启动方式，并含 HF↔Megatron 检查点转换、FP8/NVFP4 量化示例。以 NGC 容器分发运行环境，网球/篮球示例数据集可复用脚本；目前不接受外部贡献，编解码器二进制未随仓库提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数据准备→SFT/LoRA→推理→评测的端到端流程脚本
- NeMo AutoModel 与 Megatron-Bridge 双训练栈可互换
- 可复现的 Slurm/本地启动器与 NGC 容器
- MCQ 评测加 LLM-judge 的开放式回答评估

## 适用场景

- 为网球、篮球等体育视频构建问答与多选评测数据集
- 在 Slurm 集群上微调多模态视频-音频模型
- 将训练好的检查点做 FP8/NVFP4 量化后用于推理

## 场景标签

`多模态` `微调` `模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L5: This repository provides a starter kit for sports-intelligence built on **NVIDIA AI stack**: playbooks, training rec
> L13: - End-to-end path: annotation → QA/MCQ data prep → SFT/LoRA → inference → evaluation
> L31: - **NeMo AutoModel** — full SFT and LoRA; generic (local) and Slurm launchers; container `nemo-automodel:26.06.00`.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/sports-intelligence-playbooks 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 67 --> 103
    line [70, 86, 87, 88, 89, 92, 93, 94, 95, 96, 97, 99, 100, 100]
```

2026-11-07 70 → 2026-12-07 100（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `05b9200f7d8d` · [字段定义](../../DATASET.md)*
