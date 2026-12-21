# ariannamethod/ariannamethod.ai

⭐ 20 · C · LGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/ariannamethod/ariannamethod.ai) · [官网](https://ariannamethod.com) · 组织维护

**用纯 C 定义、训练与运行 transformer 的编程语言**

AML 是以 C 实现的机器学习语言，提供数组、矩阵、autograd、异步与注意力等原语，每条命令映射到具体 C 操作。核心为两个 C 文件（libaml.a），不含 Python/PyTorch 依赖。自带 Janus 参考架构（Content/RRPRAM/Echo 三路注意力、字段记忆、反向自动微分），附 176M 参数模型训练结果与三个 SFT voice。推理可链接 Go 编写的 Yent 引擎加载 GGUF 模型。通过 git clone 后 make 构建，BLAS、CUDA、NoTorch 为可选后端；未提供 pip/docker 安装途径。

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

- 核心为两个 C 文件，标量路径零外部依赖（仅 libc/libm/libpthread）
- Janus 架构：三路注意力加字段记忆，176M 模型附训练指标
- 可选 BLAS/CUDA/cuBLAS 后端与 NoTorch 桥接
- Go 推理引擎封装为 C 共享库，支持 GGUF 模型加载

## 适用场景

- 在无 Python/PyTorch 环境下定义并训练 transformer
- 从源码构建工具链并运行 AML 程序
- 加载 GGUF 模型做本地文本生成

## 场景标签

`微调` `模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: A complete machine learning language. AML defines, trains, and runs transformers with integrated field physics — ar
> L13: Two core files, with 550 baseline runtime tests and dedicated compiler, module, and text suites. A transformer arch
> L111: git clone https://github.com/ariannamethod/ariannamethod.ai

## 星数曲线

```mermaid
xychart-beta
    title "ariannamethod/ariannamethod.ai 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-22 20 → 2026-12-21 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `796d86801dcf` · [字段定义](../../DATASET.md)*
