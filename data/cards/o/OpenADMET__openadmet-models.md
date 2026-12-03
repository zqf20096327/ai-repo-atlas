# OpenADMET/openadmet-models

⭐ 63 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/OpenADMET/openadmet-models) · [官网](https://docs.openadmet.org/en/latest/) · 组织维护

**面向 ADMET 预测任务的机器学习建模工具库**

openadmet-models 提供 OpenADMET 项目中机器学习架构与训练流程的实现，目标是给出一致的框架，用于快速开发、实验和原型化 ADMET（吸收、分布、代谢、排泄、毒性）预测模型。库内包含传统机器学习方法、深度学习模型和主动学习工作流。安装支持 pixi、uv、pip、conda 四条路线，区分 CPU 与 CUDA 环境；macOS 上 uv/pip 因 OpenMP 运行时冲突暂不支持，需用 pixi 或 conda。以 Python 库形式提供，附 CLI 与在线 Colab 教程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 包含传统机器学习、深度学习模型与主动学习工作流
- 支持 pixi/uv/pip/conda 四条安装路线，区分 CPU/CUDA 环境
- 提供 CLI（openadmet 命令）与 Google Colab 在线示例

## 适用场景

- 构建和训练 ADMET 性质预测模型
- 对候选分子的吸收/代谢/毒性等性质做预测实验
- 通过 Colab 教程快速上手 ADMET 建模流程

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L8: `openadmet-models` contains implementations of machine learning architectures and training routines for use in the O
> L10: The library includes traditional machine learning methods, deep learning models, and active learning workflows. It 

## 星数曲线

```mermaid
xychart-beta
    title "OpenADMET/openadmet-models 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-26", "2026-12-03"]
    y-axis "stars" 60 --> 64
    line [62, 61, 63, 62, 63, 63]
```

2026-10-31 62 → 2026-12-03 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `229cd16f303f` · [字段定义](../../DATASET.md)*
