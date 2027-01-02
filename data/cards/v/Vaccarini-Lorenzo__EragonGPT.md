# Vaccarini-Lorenzo/EragonGPT

⭐ 6 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Vaccarini-Lorenzo/EragonGPT) · [官网](https://lorenzovaccarini.com/?project=eragongpt) · 个人维护

**从 Bigram 到 GPT 的语言模型实验路线图，以 Eragon 语料训练**

一个个人学习性质的语言模型实验项目：从最简单的字符级 Bigram 基线出发，逐步叠加自注意力头、多头注意力、多层 block、残差连接、LayerNorm 与 MLP，最终扩展至 10.8M/25.6M 参数的 decoder-only Transformer，并增加 Byte-Level BPE 分词实验。语料为 Inheritance Cycle 四部曲清洗文本（约 350 万字符）。README 逐步给出各架构的参数量、训练/验证损失与生成样例，并提供在线演示页面；仓库只共享源代码，不含语料或训练权重。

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

- 8 个递进实验：Bigram→自注意力→多头→堆叠 block→Pre-LN GPT→规模扩展→Dropout→BPE
- 每个实验给出参数量、超参、训练/验证损失与 200 字符生成样例
- BPE 实验将损失归一化为 nats/char 与 bits-per-byte 以保证可比
- 面向 Eragon 语料的字符级与 token 级语言模型对比

## 适用场景

- 学习 decoder-only Transformer 各组件对损失的贡献
- 参考小型语料上字符级与 BPE 分词的训练差异
- 复现 Karpathy 式的从零构建 GPT 练习

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: A small personal exercise to experiment with decoder-only transformer architectures, largely inspired by Andrej Karp
> L11: As a learning excercise, rather than jumping straight to a finished Transformer, the experiments below are built ad
> L13: All runs were trained on the cleaned *Inheritance Cycle* corpus (`3,508,990` characters, `90` unique characters, `9

## 星数曲线

```mermaid
xychart-beta
    title "Vaccarini-Lorenzo/EragonGPT 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2027-01-01 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8b11d3293cde` · [字段定义](../../DATASET.md)*
