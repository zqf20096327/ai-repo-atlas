# ashworks1706/llm-from-scratch

⭐ 16 · Jupyter Notebook · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/ashworks1706/llm-from-scratch) · [官网](https://colab.research.google.com/github/ashworks1706/llm-from-scratch/blob/main/tutorial.ipynb) · 个人维护

**从零实现 ML/LLM 的个人学习仓库：含模型、训练、推理笔记**

作者以个人学习为中心，从底层实现机器学习与 LLM 相关组件，每个部分附数学推导、直觉与设计选择的笔记。仓库按 foundations、models、training、inference、alignment、generalization 等目录组织，含 Llama3/DeepSeekV3 等架构实现、量化与 KV cache 等推理主题、可解释性与安全对齐主题，并维护一份带进度勾选的 TODO 学习清单；部分文件仍为脚手架或含语法错误待修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖模型架构实现、训练（SFT/LoRA/RL/蒸馏）、推理系统与对齐五大主题
- TODO 清单按学习顺序组织并标注完成状态
- Python 参考实现与 Rust（candle）/CUDA 内核双轨学习路径

## 适用场景

- 参考从零实现 Llama、Mamba 等模型架构的代码与笔记
- 学习量化、KV cache、批处理等推理系统主题
- 按 TODO 清单规划 LLM 底层原理的系统学习路线

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: this repository is where i build machine learning models from scratch to deeply understand how they work. everything
> L3: the focus is on three areas, inference, alignment and generalization. foundations, models and training are the share
> L9: models has the architecture implementations, from llama3, mixtral, deepseekv3 and paligemma2 to the 2026 hybrids lik

## 星数曲线

```mermaid
xychart-beta
    title "ashworks1706/llm-from-scratch 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `314952f0253f` · [字段定义](../../DATASET.md)*
