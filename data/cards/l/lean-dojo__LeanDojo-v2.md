# lean-dojo/LeanDojo-v2

⭐ 176 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/lean-dojo/LeanDojo-v2) · [官网](https://leandojo.org/) · 组织维护 · 中文 README

**面向研究者的 Lean 4 AI 定理证明训练与部署框架**

面向 Lean 4 形式化定理证明的端到端工具包，覆盖仓库追踪、数据集生成、模型微调与证明搜索部署。核心机制包括：追踪本地与 GitHub 仓库提取定理语句与证明状态；提供 SFT/GRPO/检索三种训练器（基于 Hugging Face + DeepSpeed + LoRA）；三种 agent（HFAgent 本地推理、ExternalAgent 走 HF Inference API、LeanAgent 终身学习+检索增强）配对相应 prover，经 Pantograph 与 Lean 交互执行 tactic。运行需 Python≥3.11、CUDA GPU 与 elan 工具链，并要求 GitHub access token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仓库追踪生成定理/证明状态/前提数据集，带缓存与 JSONL 输出
- 三种 agent：本地 HF 模型、HF Inference API 外部模型、检索增强终身学习 LeanAgent
- SFT（含 LoRA）、GRPO 强化学习、稠密检索三种训练器
- LeanProgress 集成预测剩余证明步数以给 tactic 打分

## 适用场景

- 从 GitHub 上的 Lean 仓库提取定理数据并微调自有证明模型
- 无本地 GPU 时调用托管大模型批量尝试证明定理
- 构建按难度排序的跨仓库终身学习训练课程

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L12: LeanDojo is an end-to-end framework for training, evaluating, and deploying AI-assisted theorem provers for Lean 4.
> L18: LeanDojo traces local and GitHub repositories to extract theorem statements, proof states, tactics, and premises fo
> L26: **HFAgent** runs Hugging Face models locally. **ExternalAgent** calls hosted models through the Hugging Face Infere

## 星数曲线

```mermaid
xychart-beta
    title "lean-dojo/LeanDojo-v2 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 159 --> 177
    line [160, 163, 164, 165, 166, 168, 170, 171, 172, 174, 175, 176, 176]
```

2026-11-25 160 → 2026-12-24 176（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `aab9f4db530e` · [字段定义](../../DATASET.md)*
