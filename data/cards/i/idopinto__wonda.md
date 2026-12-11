# idopinto/wonda

⭐ 17 · C · MIT · 推送 2026-12-09 · [GitHub](https://github.com/idopinto/wonda) · [官网](https://idopinto.github.io/wonda-project-page/) · 组织维护

**面向科研的数据管线：把验证器输出策展为训练小模型的数据**

WONDA 是一篇 ICML 2026 论文的官方代码，实现一条数据策展管线：将符号验证器生成的循环不变式整理为紧凑、可证明正确的不变式，作为 SFT 训练数据用于微调小型语言模型（Qwen3、Llama-3.1-8B、Mistral-7B），微调后模型在 InvBench 硬集上配合 UAutomizer 验证器循环运行。训练使用 LoRA，实验跟踪用 W&B/Weave。运行需要 Python 3.13+、uv、CUDA GPU、UAutomizer 与 runlim。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将验证器输出策展为可证明正确的紧凑不变式训练数据
- 发布微调后的 Qwen3 模型与数据集（HuggingFace）
- 内置评估模块：correctness、speedup、VBS 等指标实现
- 支持 LoRA 训练与 Hydra 配置的多轮评估

## 适用场景

- 复现论文中 SLM 加速程序验证的实验
- 构建自己的不变式合成训练数据集
- 在程序验证工作流中接入微调后的小模型

## 场景标签

`科研工具` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Curating verifier output into training data that teaches small language models to speed up program verification.**
> L5: Official code for *Not All Invariants Are Equal: Curating Training Data to Accelerate Program Verification with SLMs
> L40: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "idopinto/wonda 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-10 17 → 2026-12-11 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `22d75fc238d5` · [字段定义](../../DATASET.md)*
