# datamllab/LoopTitan

⭐ 259 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/datamllab/LoopTitan) · [官网](https://datamllab.github.io/LoopTitan/) · 组织维护

**面向研究者的循环 MoE 语言模型开源 PyTorch 基础设施**

为 looped mixture-of-experts（MoE）语言模型研究提供的 PyTorch 基础设施：将循环位置、访问次数、专家布局等 9 种机制作为单个可读模型的配置字段，38 种配置以 lineage 树组织；提供训练前 CPU 上的预算等价估算（参数/FLOPs/KV cache 5% 匹配）、对 Transformers Qwen3-MoE 的独立数值校验、基于 TorchTitan 的 AdamW/Muon 训练与 Hugging Face 导出。每项研究与运行以公开 GitHub issue 记录，含失败路径，由 agent 按四技能规则执行。核心不依赖 Torch，模型本体需 Torch 2.14.0，训练需 CUDA 构建与 train extra。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 种循环 MoE 机制收敛为单模型配置字段，38 种配置带 lineage 谱系
- CPU 上一条命令估算参数/FLOPs/KV cache 三项预算并判定 5% 匹配
- 30 项数值对照 Transformers Qwen3-MoE 的独立校验与 checkpoint 转换测试
- 11 项研究、29 个运行任务以公开 GitHub issue 记录，失败路径保留

## 适用场景

- 在同等预算下复现或扩展 looped MoE 的训练实验
- 将自有 agent 研究结果以 pull request 形式提交进公开记录
- 在训练前比较两种配置的参数/FLOPs/KV cache 预算是否匹配
- 将训练完成的 checkpoint 导出为独立 Hugging Face 模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L14: Open PyTorch infrastructure for looped mixture-of-experts (MoE) language models.
> L115: Training runs on TorchTitan with AdamW or Muon. Initial weights, data order and validation samples do not depend o
> L21: - **Every path on the record.** Each study and each run is a public issue, failures included, written by agents (op

## 星数曲线

```mermaid
xychart-beta
    title "datamllab/LoopTitan 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 13 --> 281
    line [35, 76, 103, 121, 158, 198, 236, 259]
```

2026-11-27 35 → 2026-12-05 259（+224）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `40601d6f2248` · [字段定义](../../DATASET.md)*
