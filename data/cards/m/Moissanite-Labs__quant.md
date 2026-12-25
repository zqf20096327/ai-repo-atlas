# Moissanite-Labs/quant

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Moissanite-Labs/quant) · [官网](https://moissanite-labs.github.io/quant/) · 个人维护

**低比特权重量化研究仓库：给 LLM 本地部署者压缩权重**

围绕将模型权重舍入到低比特的量化研究仓库，与 weft（软件）和 weft-loom（研究记录）并列。核心机制是一条「只有证明才能关闭路径」的规则：维护已证明上下界的表格，任何提案先对照该表再运行。内容包括发布到 Hugging Face 的量化模型集合、siliquant Python 包（编解码器、Pareto BPW 优化器、二进制线格式）、格与排列的计数代码、CUDA/AVX-512 解码引擎及其复现步骤，并如实记录未验证的缺口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- siliquant 包零依赖纯 CPU 验证（dependencies = []），无需 PyTorch
- 已发布量化模型可在单张 8 GiB GPU 上运行
- 包含 sm_86 CUDA 与 AVX-512 CPU 两套解码内核基准
- 每项研究附计划、程序、输出与限制的记录约定

## 适用场景

- 复现或核对低比特量化模型的发布数据
- 在纯 CPU 环境下验证量化编解码器的不变量
- 参考 CUDA/AVX-512 内核基准构建自己的推理实验

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Research on rounding model weights to a few bits each (quantisation), and on the mathematics around it. It sits besi
> L22: The `siliquant` Python package (`dependencies = []`, zero PyTorch required for pure-CPU verification) packages the 

## 星数曲线

```mermaid
xychart-beta
    title "Moissanite-Labs/quant 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `49a1775bdbff` · [字段定义](../../DATASET.md)*
