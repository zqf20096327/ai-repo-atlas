# thatREAguy/Maslow

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/thatREAguy/Maslow) · 个人维护

**Rust 研究原型：预算感知层级门控与从零训练的 Candle transformer**

公开的 Rust 研究项目，研究两类机制：预算感知的层级门控（仅在剩余预算允许时加载专家并休眠卸载），以及基于 Hugging Face Candle 原语从零实现的解码器式 TinyTransformer（宽 64、字节词表、84,800 参数）。提供 verify/recall/reconstruct 等命令：verify 校验保留事实表一致性并将答案存入账本，recall 按种子语法回答被识别的查询，未识别措辞触发的神经读取结果仅为未验证提案。权重未发布，语言训练进行中；不支持接受贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 预算感知层级门控：按剩余预算加载/卸载专家
- 从零训练的 Candle TinyTransformer（84,800 参数，FP32）
- 种子语法回答 + 账本存储，神经读取仅为未验证提案
- verify/recall/reconstruct 等 CLI 命令

## 适用场景

- 复现预算感知门控与小型 transformer 的研究实验
- 在不加载权重的情况下验证事实账本的一致性
- 研究语法识别与神经读取结合的查询应答机制

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: Maslow is a public research project in Rust. It studies a budget-aware hierarchical gate that loads specialists only
> L51: The gate decides whether a specialist may run, and unloads it when it should be dormant. The language specialist is
> L61: Language training is in progress. Model weights, checkpoints, and runtime experience or structure files are not com

## 星数曲线

```mermaid
xychart-beta
    title "thatREAguy/Maslow 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6768fadef18d` · [字段定义](../../DATASET.md)*
