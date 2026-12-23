# ai-glimpse/toyllm

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/ai-glimpse/toyllm) · [官网](https://ai-glimpse.github.io/toyllm/) · 个人维护

**从零实现 GPT-2 的教学库：训练、生成与解码优化**

以小型 PyTorch 实现为载体的语言模型学习项目：单个文件包含分词入口、模型尺寸定义、注意力与 transformer 块及 checkpoint 加载，从零预训练两层 GPT-2（无需预训练权重）。提供训练（预训练/微调 Qwen）与推理（贪心解码、温度与 top-k 采样、KV cache、投机采样）两条路径，附带 KV cache 基准脚本、注意力与微调 Jupyter notebook，以及离线 pytest、lint 与 95% 覆盖率检查的开发流程。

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

- 单文件实现 GPT-2：分词、模型结构、checkpoint 加载
- 解码技术覆盖 greedy、temperature、top-k、KV cache 与投机采样
- 提供 Qwen 微调 notebook 与注意力可视化 notebook
- 基准脚本对比 KV cache 与否的解码耗时

## 适用场景

- 跟随代码逐块理解 transformer 与 GPT-2 内部机制
- 在短篇文本上从零跑通一次预训练
- 实验对比不同解码策略与投机采样的速度

## 场景标签

`教程课程` `模型训练` `微调` · 领域:学习与行业

## 证据(README 行号)

> L3: Learn how a language model works by reading one small PyTorch implementation at a time.
> L16: ## Train a tiny GPT-2

## 星数曲线

```mermaid
xychart-beta
    title "ai-glimpse/toyllm 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-24 26 → 2026-12-23 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5aadf146184a` · [字段定义](../../DATASET.md)*
