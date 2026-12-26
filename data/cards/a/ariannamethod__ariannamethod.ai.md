# ariannamethod/ariannamethod.ai

⭐ 20 · C · LGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/ariannamethod/ariannamethod.ai) · [官网](https://ariannamethod.com) · 组织维护

**用纯 C 定义、训练和运行 transformer 的编程语言**

AML 是一种以纯 C 实现的机器学习语言，命令映射到具体 C 操作，覆盖数组、矩阵、autograd、异步与因果注意力；内置 Janus transformer 架构（Content/RRPRAM/Echo 三路注意力与场叠加），提供 176M 参考模型与三个 SFT voice，训练结果附 val bpb 指标。核心为两个 C 文件（libaml.a），无 Python/PyTorch 依赖；BLAS/Accelerate 与 CUDA 为可选后端，Go 推理引擎与 NoTorch 桥接亦可选。需 make 编译安装，README 要求先阅读其宣言与可接受使用政策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 核心为两个 C 文件，550 个基线运行时测试
- Janus 架构：三路注意力、场叠加、反向 autodiff
- 可选 CUDA/cuBLAS、BLAS、NoTorch、Go 推理后端
- make install 支持 /usr/local 等前缀系统安装

## 适用场景

- 在无 Python/PyTorch 环境中训练小型 transformer
- 通过 PROPHECY/VELOCITY 等命令在推理时操控 logits
- 加载 GGUF 模型进行生产推理
- 在 C 项目中直接链接 libaml.a 嵌入模型能力

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: A complete machine learning language. AML defines, trains, and runs transformers with integrated field physics — ar
> L13: Two core files, with 550 baseline runtime tests and dedicated compiler, module, and text suites. A transformer arch
> L87: GENERATE "What is resonance?" MAX_TOKENS 100

## 星数曲线

```mermaid
xychart-beta
    title "ariannamethod/ariannamethod.ai 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `5550dbd2926b` · [字段定义](../../DATASET.md)*
