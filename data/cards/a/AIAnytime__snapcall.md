# AIAnytime/snapcall

⭐ 4 · Python · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/AIAnytime/snapcall) · 个人维护

**训练/评估/部署校准决策模型的 CLI+仪表盘工具包**

Snapcall 是一个开源工具包，用于在任意开源模型上训练、评估和部署 Jev 风格的 System One 决策模型：输入状态与类型化问题，一次前向传播输出每个选项的校准概率，支持 choice/score/noul 三种题型。训练流程为 SFT → RLCD → temperature scaling，提供 PyPI 安装、Gradio 风格仪表盘、CLI 与 Python API 三种入口，数据支持 Hugging Face 数据集、本地 JSONL/CSV、LLM 合成数据与 Faker 模板四种来源。限制：仅支持文本状态，QLoRA 需要 CUDA 与 bitsandbytes，部分决策模型 checkpoint 为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SFT → RLCD → temperature scaling 的校准优先训练流程
- 检测 CUDA/Apple Silicon/CPU 并自动选择适配模型与 micro-batch
- 数据四种来源：HF 数据集、本地文件、LLM 合成、Faker 模板（无需 API key）
- 提供 /v1/systemone 兼容服务端点与一键推送 Hugging Face Hub

## 适用场景

- 为客服工单分类训练校准的概率决策模型
- 在笔记本 CPU/Apple Silicon 上快速训练小模型
- 用 LLM 合成数据生成领域决策训练集
- 将训练好的决策模型以 API 服务部署

## 场景标签

`微调` `模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L5: An open-source toolkit to **train, evaluate and deploy** calibrated System One decision models (Jev-style):
> L52: - 🎯 **Calibration-first training**: SFT → **RLCD** (Reinforcement Learning for Calibrated Decisions) → temperature 
> L57: - 🚀 **Ship it**: a playground, one-click push to the Hub with an auto-generated model card, and a System One compat

## 星数曲线

```mermaid
xychart-beta
    title "AIAnytime/snapcall 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `dce41baaf19c` · [字段定义](../../DATASET.md)*
