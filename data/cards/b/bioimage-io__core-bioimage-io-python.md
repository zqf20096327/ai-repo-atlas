# bioimage-io/core-bioimage-io-python

⭐ 40 · Jupyter Notebook · MIT · 推送 2026-12-17 · [GitHub](https://github.com/bioimage-io/core-bioimage-io-python) · [官网](https://bioimage-io.github.io/core-bioimage-io-python) · 组织维护

**加载、运行与打包 bioimage.io 模型的 Python 库**

bioimageio.core 是一个 Python 包，实现 bioimage.io 模型的预测，包含标准化的前处理与后处理操作；模型以 bioimageio.spec 资源描述表示。此外提供模型权重格式转换功能，并可计算用于预处理的选定数据集统计量。提供 CLI（bioimageio 命令），日志通过 loguru 控制，可经 LOGURU_LEVEL 环境变量配置。文档提供 Colab 示例笔记本，开发环境用 conda 加 pip install -e 搭建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 实现 bioimage.io 模型的预测，含标准化前/后处理
- 支持模型权重格式转换与数据集统计量计算
- 提供 bioimageio CLI 与 loguru 日志控制
- 以 bioimageio.spec 资源描述表示模型

## 适用场景

- 加载并运行 bioimage.io 上的生物图像分析模型
- 对模型推理做标准化预处理与后处理
- 在不同权重格式间转换模型
- 校验和保存 bioimageio.spec 资源描述

## 场景标签

`图像视频处理` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L11: `bioimageio.core` is a python package that implements prediction with bioimage.io models
> L12: including standardized pre- and postprocessing operations.

## 星数曲线

```mermaid
xychart-beta
    title "bioimage-io/core-bioimage-io-python 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-11-23 40 → 2026-12-22 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f49609b05653` · [字段定义](../../DATASET.md)*
