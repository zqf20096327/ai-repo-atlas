# jiaminres/drop-the-ffn

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/jiaminres/drop-the-ffn) · 个人维护 · 中文 README

**研究项目：用列注意力替换 FFN 的 107M TinyStories 语言模型**

一个 107M 参数的 Transformer 语言模型实验：在 8 个 Transformer 块中用 per-token 列注意力（column attention）替换静态 FFN，使每个 token 用自身激活决定 512 通道的混合方式，序列成本 O(n)。发布 checkpoint、验证损失与困惑度，并与官方 TinyStories-2Layers-33M 在同一数据划分上对比；附去重后的验证集说明、复现评分脚本、CPU 离线文本生成脚本及从头训练/续训/损失面板/权重导出工具。作者另有机制推导与个人思考章节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 列注意力机制：token 自算通道混合权重，替换全部 FFN
- 发布 107M checkpoint，可在 CPU 离线生成故事
- 与官方 TinyStories-2Layers-33M 的 NLL/困惑度对比及复现评分脚本
- 提供训练、续训、实时损失面板与权重导出脚本

## 适用场景

- 在 CPU 上离线生成 TinyStories 风格故事
- 复现并核对论文式验证集 NLL 与困惑度评分
- 从头训练该架构并导出自己的推理权重

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: This 107M-parameter language model replaces the static feed-forward network (FFN) in all eight Transformer blocks wi
> L9: We want capable language models to run directly on personal computers and robots, with less reliance on cloud infere

## 星数曲线

```mermaid
xychart-beta
    title "jiaminres/drop-the-ffn 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-18", "2026-12-31"]
    y-axis "stars" 10 --> 16
    line [11, 14, 15, 15]
```

2026-12-06 11 → 2026-12-31 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7f2d19bbe8ea` · [字段定义](../../DATASET.md)*
