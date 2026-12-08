# amaarsyed/gpt2-rkt

⭐ 4 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/amaarsyed/gpt2-rkt) · [官网](https://gpt2-rkt.vercel.app) · 个人维护

**纯 Racket 实现的 GPT-2 124M 推理引擎，生成文本**

用 Racket CS 实现的 GPT-2 Small（124M）推理引擎，包含字节级 BPE 分词器、safetensors 权重加载器、12 层 transformer 前向（含 KV 缓存）与采样器，通过命令行或 Racket API 生成文本。不使用 C 扩展、BLAS、FFI 或 Python 运行时，并行依赖 Racket futures。输出经 PyTorch fp32 fixture 对比校验（误差阈值 1e-3）。限制：无 GPU/硬件加速，仅推理不训练，上下文上限 min(1024, n_positions)，采样仅 greedy/temperature/top-k。需完整 Racket CS 9.3 发行版，权重文件不在 git 中需脚本拉取。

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

- 纯 Racket 实现：无 BLAS、无 FFI、无 C 扩展，运行时不依赖 Python
- 读取 Hugging Face 标准 safetensors 权重文件
- 与 eager PyTorch 参考实现对齐校验（隐藏状态/logits/greedy token）
- 提供在线逐阶段前向传播可视化讲解站点（site/）

## 适用场景

- 在只有 Racket 环境的机器上运行 GPT-2 文本生成
- 逐阶段阅读 transformer 推理实现细节
- 对照 PyTorch fixture 验证推理数值正确性
- 在 Linux/macOS（Windows 经 WSL/Git Bash）上从命令行生成文本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: GPT-2 (124M) is small enough to read and large enough to talk. This repository is that model in Racket: the byte-lev
> L7: - **Nothing else runs**: no C extension, no BLAS, no FFI, no Python at runtime.
> L119: - **Inference only:** the engine doesn't train, and dropout is off.

## 星数曲线

```mermaid
xychart-beta
    title "amaarsyed/gpt2-rkt 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-08 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6aed74df64ca` · [字段定义](../../DATASET.md)*
