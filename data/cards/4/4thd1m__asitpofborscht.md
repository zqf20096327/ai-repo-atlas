# 4thd1m/asitpofborscht

⭐ 99 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/4thd1m/asitpofborscht) · [官网](https://sitp.ai) · 个人维护

**从零实现深度学习框架与 GPT 的配套教材代码库**

托管 sitp.ai 教科书的代码仓库：读者先用教学框架 borscht 训练 nanogpt，随后逐步实现该框架本身，内容按张量/自动微分/GPU 内核/编译器/推理运行时五部分组织，覆盖从 bigram 到 GPT 类模型的 17 个模型实现与对应的 autograd、nn、optim 模块。运行需自备 Python 与 Rust 工具链（通过 setup.sh 安装），README 未提供预构建安装包或 Docker 途径。面向希望以动手实现方式学习深度学习系统的读者。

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

- 从零实现教学深度学习框架 borscht（Tensor/autograd/nn/optim）
- 17 个模型覆盖 bigram 到 GPT 类架构（RNN/LSTM/Transformer 等）
- Rust FFI 与 CUDA Rust 内核实现（CPU/GEMM/GPU 优化章节）
- 附教科书章节链接，源码以 literate programming 形式呈现

## 适用场景

- 跟随教材从零训练 nanogpt 并实现自动微分框架
- 学习 CPU 到 GPU 的 GEMM 内核优化路径
- 理解编译器与推理引擎在深度学习系统中的位置

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository hosts the https://sitp.ai textbook under ./sitp where you will train `nanogpt`
> L42: Deep neural framework you both use and implement throughout the SITP textbook, located in `./borscht`:

## 星数曲线

```mermaid
xychart-beta
    title "4thd1m/asitpofborscht 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-21", "2026-11-29"]
    y-axis "stars" 96 --> 100
    line [97, 98, 99, 99]
```

2026-11-08 97 → 2026-11-29 99（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8a43f7c94fb4` · [字段定义](../../DATASET.md)*
