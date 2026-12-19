# peremartra/Rearchitecting-LLMs

⭐ 85 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/peremartra/Rearchitecting-LLMs) · [官网](https://hubs.la/Q040tvsK0) · 个人维护

**LLM 结构化优化教程书配套代码：剪枝/蒸馏/量化实践**

Manning 图书《Rearchitecting LLMs》官方代码仓库，包含 13 章配套 Jupyter notebook，覆盖深度/宽度剪枝、知识蒸馏恢复、LoRA/DoRA 微调与量化、注意力优化、MoE 动态路由、神经元级偏差剪枝（Fair Pruning）等内容。面向需要理解 LLM 内部结构并优化模型的 AI 从业者；多数 notebook 可在免费 Colab T4 上运行，部分需 L4/A100，也支持在 Apple Silicon Mac 上经 MPS 本地运行，并提供面向课程/读书会的 GitHub Discussions 实验室流程。最佳使用体验需配合书籍本体。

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

- 13 章 notebook 覆盖深度/宽度剪枝、蒸馏恢复、LoRA/DoRA 与量化
- Fair Pruning：神经元级偏差感知剪枝（原始方法论）
- 设备自适应代码：CUDA→MPS→CPU 顺序选择，经 torch.accelerator API
- 提供课程/读书会 fork 与 Discussion 实验室 seeding 工作流

## 适用场景

- 学习将大型预训练模型压缩为专用小型模型
- 对 Llama/Gemma/Qwen 做结构剪枝后用蒸馏恢复能力
- 在教学场景组织学生完成剪枝/蒸馏实验并互评结果
- 用领域数据微调替代生产中的 agent API 调用

## 场景标签

`教程课程` `微调` `模型量化` · 领域:学习与行业

## 证据(README 行号)

> L16: *This is the official repository for the book [Rearchitecting LLMs - Structural techniques for efficient models](
> L21: The book teaches **optimization techniques** for transforming large pre-trained models into efficient Small Languag
> L43: |✅|4 · Building smaller and faster LLMs with depth pruning|Block removal, caputure block importance with python hoo

## 星数曲线

```mermaid
xychart-beta
    title "peremartra/Rearchitecting-LLMs 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-19"]
    y-axis "stars" 79 --> 86
    line [80, 81, 82, 83, 84, 85, 85]
```

2026-11-20 80 → 2026-12-19 85（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9a303c664997` · [字段定义](../../DATASET.md)*
