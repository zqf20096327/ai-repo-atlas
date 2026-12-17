# lucidrains/x-transformers

⭐ 5,970 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/lucidrains/x-transformers) · 个人维护

**面向深度学习研究者的一站式 Transformer 架构实验库**

提供 PyTorch 实现的全注意力 Transformer 库，覆盖 encoder-only（BERT 类）、decoder-only（GPT 类）、encoder-decoder 与 ViT 图像分类、图像描述等结构。核心机制是把多篇论文提出的实验性特性做成开关参数：Flash Attention、持久记忆注意力、RMS/L2 归一化、GLU 变体、无偏置前馈、ReLU²、稀疏注意力、talking-heads、MQA/GQA、注意力门控、层重排（sandwich coefficient）与层间权重共享等。通过 pip 安装，无 CLI 界面，以 Python API 方式使用。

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

- 以参数开关形式集成多篇论文的实验性注意力/归一化/前馈特性
- 覆盖 encoder/decoder/ViT 多种 Transformer 结构与图文模型示例
- 支持 attn_flash 调用 PyTorch 2.0 的 Flash Attention CUDA 内核
- 附大量 arXiv 论文链接说明每项特性的来源与设置方法

## 适用场景

- 按论文复现或实验不同 Transformer 架构变体
- 搭建文本、图像分类或图像描述任务的模型基线
- 通过开关对比 Flash Attention、记忆 token 等特性对训练的影响

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: A concise but fully-featured transformer, complete with a set of promising e**x**perimental features from various pa
> L87: ## Features
> L103: You can use it in this repository by setting `attn_flash` to `True` and enjoy the immediate memory savings and inc

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/x-transformers 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 5961 --> 5972
    line [5962, 5964, 5966, 5967, 5969, 5968, 5969, 5968, 5967, 5968, 5969, 5971, 5970]
```

2026-11-18 5,962 → 2026-12-17 5,970（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `088568f547b6` · [字段定义](../../DATASET.md)*
