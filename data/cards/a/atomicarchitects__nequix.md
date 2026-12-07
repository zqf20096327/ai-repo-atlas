# atomicarchitects/nequix

⭐ 81 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/atomicarchitects/nequix) · [官网](https://arxiv.org/abs/2601.07742) · 组织维护

**面向材料科研的低成本训练原子间势基础模型**

Nequix 提供材料科学领域的机器学习原子间势基础模型源码与预训练权重，包含 5 个模型变体（基于 MPtrj、OMat24 等数据集训练）。使用方式包括：通过 ASE calculator 以 JAX 或 torch 后端执行计算（支持解析 Hessian）、用 nequix_train 命令基于 YAML 配置文件训练模型、以及声子微调（PFT）流程。README 给出复现训练所需的数据下载与预处理脚本，训练规模标注为单节点 4 x A100 数十至百余小时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 安装:github 包 `release-assets` 月下载无数据

## 能力要点

- 5 个预训练模型权重（nequix-mp-1 / omat-1 / oam-1 及 PFT 变体）
- ASE calculator 支持 jax 与 torch 双后端，JAX 后端支持解析 Hessian
- YAML 配置驱动的 nequix_train 训练命令与多 GPU torchrun 支持
- 声子微调（PFT）流程及预训练权重与预处理数据下载脚本

## 适用场景

- 材料性质模拟中用预训练势做 ASE 计算
- 复现基础模型训练或在自己的数据上训练原子间势
- 用声子微调模型做声子计算

## 场景标签

`科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L3: Source code and model weights for the Nequix foundation model, and Phonon fine-tuning (PFT).
> L35: Using `nequix.calculator.NequixCalculator`, you can perform calculations in
> L74: Models are trained with the `nequix_train` command using a single `.yml`

## 星数曲线

```mermaid
xychart-beta
    title "atomicarchitects/nequix 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 79 --> 82
    line [80, 81, 81]
```

2026-11-07 80 → 2026-12-07 81（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b1fbc13f8307` · [字段定义](../../DATASET.md)*
