# quchangle1/DRAFT

⭐ 59 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/quchangle1/DRAFT) · [官网](https://arxiv.org/abs/2410.08197) · 个人维护

**ICLR 2025 论文实现：通过自驱动交互自动优化 LLM 工具文档**

论文《From Exploration to Mastery: Enabling LLMs to Master Tools via Self-Driven Interactions》（ICLR 2025 Oral）的官方实现。DRAFT 依据 LLM 与外部工具交互产生的反馈，自动调整和优化工具文档，使 LLM 更好地理解和使用工具。流程包括：运行 DRAFT.py 生成修订后的工具文档，用 Inference_DFSDT 在修订文档上做推理（可通过命令行参数指定模型、数据集与方法），再用 Cal_path_rate 计算路径率评估。数据依赖 ToolBench 与 RestBench 数据集，需配置 OpenAI、RapidAPI、TMDB、Spotify 等 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 LLM 与工具交互反馈自动修订工具文档
- 提供推理脚本 Inference_DFSDT，支持命令行指定模型/数据集/方法
- 提供路径率计算脚本，支持 ToolBench 与 RestBench 基准评估
- 提供预处理工具文档，可替代自行下载提取

## 适用场景

- 研究工具学习方法时复现论文实验
- 为 LLM 的工具调用优化工具文档
- 在 ToolBench/RestBench 基准上评估工具使用效果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: Due to the inherent understanding gap between LLMs and humans, inefficiencies and inaccuracies within existing tool
> L22: DRAFT is designed to dynamically adjust and optimize tool documentation based on the interaction feedback between L

## 星数曲线

```mermaid
xychart-beta
    title "quchangle1/DRAFT 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 58 --> 60
    line [59, 59]
```

2026-12-21 59 → 2026-12-23 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `debb3f61e41b` · [字段定义](../../DATASET.md)*
