# supernovae/model-lab

⭐ 110 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/supernovae/model-lab) · [官网](https://kybern.dev) · 个人维护

**给研究者的 YAML 声明式语言模型训练与实验平台**

Kybern Model Lab（klab）是一个开源语言模型工程与实验平台：用 YAML 声明模型架构、数据配比、训练计划与评估协议，平台完成语料准备、训练与切分、行为与机制探针评分，并将每次运行封装为可复现记录。覆盖预训练、长上下文、蒸馏、RLVR 及 Hugging Face/vLLM 导出；通过 try/sweep 对变体与基线做对照实验并输出封存的比较报告。需 Python 3.14 与 uv，支持 CPU 与多类 GPU 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 声明架构、数据配比与训练计划，运行记录封存可复现
- try/sweep 对照实验工作流与分级行为探针
- 支持 Dense/GQA/MLA/稀疏注意力、MoE 与稀疏记忆层
- 多后端矩阵：CUDA/ROCm/XPU/MPS/MLX/CPU，含多 GPU FSDP

## 适用场景

- 从原始文本语料训练出一个可采样的自定义语言模型
- 以最小 delta 对架构假设做基线对照实验
- 在单机笔记本或多 GPU 工作站上做消融与扫描
- 将训练好的模型导出为 Hugging Face / vLLM 格式

## 场景标签

`模型训练` `MLOps` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16: **Kybern Model Lab (`klab`)** is an open-source language model engineering and experimentation platform. Declare yo
> L18: From rapid single-GPU ablations to **60B+ hybrid sparse-memory models** on commodity multi-GPU workstations (`4× In
> L50: Requires Python 3.14 and uv on Linux, WSL2, or macOS:

## 星数曲线

```mermaid
xychart-beta
    title "supernovae/model-lab 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33 --> 105
    line [39, 75, 84, 94, 95, 97, 98, 99, 99]
```

2026-12-21 39 → 2027-01-02 99（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e9958631a72f` · [字段定义](../../DATASET.md)*
