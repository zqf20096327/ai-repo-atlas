# Slightlyhug/OmniK

⭐ 6 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Slightlyhug/OmniK) · [官网](https://doi.org/10.5281/zenodo.24533479) · 个人维护

**预测赖氨酸位点八类翻译后修饰的多模态模型与基准**

OmniK 在赖氨酸位点同时预测八种 PTM 标签，融合 ESM-2 序列嵌入、ESM-IF1 结构嵌入、局部残基图与微环境特征，配合任务专属预测头与可学习任务注意力；标签部分观测，未知标签在训练与评估中被掩码。发布包含源码、Zenodo 上的固定基准划分与预训练权重、以及 LysPTM-StateDB 下游资源。代码 MIT 许可，数据与权重 CC BY 4.0。完整基准的 FASTA/PDB 与预计算特征未随本版本存档，精确复现需历史输入结构。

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

- 八任务联合预测：泛素化、SUMO 化、琥珀酰化、甲基化等固定顺序输出
- ESM-2 + ESM-IF1 + 残基图 + 微环境特征的多模态输入，547 维图输入
- Zenodo 提供固定 train/val/test 划分与 919.47 MB 预训练 checkpoint
- 提供单蛋白 PITPNA（Q00169）28 位点的一命令演示工作流

## 适用场景

- 对蛋白质赖氨酸位点批量预测八类 PTM 概率
- 用固定基准划分做翻译后修饰预测的基准对比
- 基于 LysPTM-StateDB 做扰动与互作下游分析

## 场景标签

 · 领域:计算生物学/蛋白质修饰预测

## 证据(README 行号)

> L10: OmniK predicts eight PTM labels at a lysine site by combining ESM-2 sequence embeddings, ESM-IF1 structure embeddin
> L98: The recorded training environment uses **Linux x86_64, Python 3.10, PyTorch 2.4.1, and CUDA 12.1**. The released GP

## 星数曲线

```mermaid
xychart-beta
    title "Slightlyhug/OmniK 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-03 3 → 2026-12-20 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f4068768fe05` · [字段定义](../../DATASET.md)*
