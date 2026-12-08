# bioimage-io/core-bioimage-io-python

⭐ 40 · Jupyter Notebook · MIT · 推送 2026-12-04 · [GitHub](https://github.com/bioimage-io/core-bioimage-io-python) · [官网](https://bioimage-io.github.io/core-bioimage-io-python) · 组织维护

**生物图像模型的加载、预测与打包 Python 库**

bioimageio.core 是一个 Python 包，实现对 bioimage.io 模型的预测，包含标准化的前后处理操作；模型以 bioimageio.spec 资源描述表示。此外提供模型权重格式转换功能与用于预处理的数据集统计量计算。通过 PyPI 与 conda 分发，提供 Colab 示例笔记本演示资源描述的保存、加载与格式校验，开发环境可用 conda 加 pip install -e 搭建，日志基于 loguru 并可通过 LOGURU_LEVEL 环境变量控制。项目声明使用 AI 辅助开发（aidecl.yaml）。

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

## 能力要点

- 实现 bioimage.io 模型的预测及标准化前后处理
- 提供模型权重格式转换与数据集统计量计算
- 模型以 bioimageio.spec 资源描述标准化表示
- 提供 Colab 示例笔记本与 bioimageio CLI

## 适用场景

- 加载并运行 bioimage.io 上的生物图像分析模型
- 在不同权重格式间转换模型
- 校验和打包生物图像模型资源描述

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: `bioimageio.core` is a python package that implements prediction with bioimage.io models
> L12: including standardized pre- and postprocessing operations.

## 星数曲线

```mermaid
xychart-beta
    title "bioimage-io/core-bioimage-io-python 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-11-08 40 → 2026-12-08 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `90fa6b7ced55` · [字段定义](../../DATASET.md)*
