# 4thd1m/asitpofborscht

⭐ 100 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/4thd1m/asitpofborscht) · [官网](https://sitp.ai) · 个人维护

**从零实现深度学习框架并训练 nanogpt 的在线教材仓库**

托管 sitp.ai 教科书内容的代码仓库：分三条主线——在 ./models 中沿历史脉络实现从 Bigram 到 GPT 系列的语言模型，在 ./borscht 中先使用再亲手实现教学用深度学习框架（Tensor、autograd、nn、optim），以及 CPU/GPU 内核优化、张量编译器与推理运行时的进阶章节。以 literate programming 源码形式呈现，需 Python 与 Rust 工具链，通过 setup.sh 初始化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分三阶段实现 17 个语言模型：Markov/感知机、RNN/LSTM/CNN/Attention、GPT 到 o1
- 从零实现 borscht 框架：Tensor、自动微分、优化器、编译器路径
- 包含 GPU 内核优化章节：GEMM 线程化到 CUDA Rust 与 Volta→Blackwell 架构演进
- 运行 borscht/setup.sh 初始化 Python 与 Rust 工具链

## 适用场景

- 系统学习从数组到张量编译器的深度学习系统内部实现
- 按历史脉络理解语言模型架构演进
- 自己动手写 autograd 与 GPU kernel

## 场景标签

`教程课程` `模型训练` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository hosts the https://sitp.ai textbook under ./sitp where you will train `nanogpt`
> L40: Deep neural framework you both use and implement throughout the SITP textbook, located in `./borscht`:

## 星数曲线

```mermaid
xychart-beta
    title "4thd1m/asitpofborscht 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-23"]
    y-axis "stars" 98 --> 101
    line [99, 100, 100]
```

2026-11-24 99 → 2026-12-23 100（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `809312b2daee` · [字段定义](../../DATASET.md)*
