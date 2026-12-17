# IFCA-Advanced-Computing/frouros

⭐ 263 · Python · BSD-3-Clause · 推送 2026-12-14 · [GitHub](https://github.com/IFCA-Advanced-Computing/frouros) · [官网](https://frouros.readthedocs.io) · 组织维护

**ML 系统漂移检测 Python 库：监测概念漂移与数据漂移**

面向机器学习系统提供漂移检测算法的 Python 库，覆盖概念漂移（DDM、ADWIN、EDDM 等流式方法）与数据漂移（KS 检验、MMD、KL 散度等批处理与流式方法），每个算法附原始论文引用。通过 pip 安装，提供 readthedocs 文档与示例代码，并有 SoftwareX 论文可供引用。项目明确声明只做漂移检测，不包含异常检测、对抗样本检测等功能。被 AI4EOSC、EOSC-ARENA、iMagine 等 EU 项目用于 ML 管线中的漂移检测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 30 余种概念漂移与数据漂移检测算法，附文献引用
- 支持流式与批处理两类漂移检测场景
- BSD-3-Clause 许可，经 pip 安装并附 SoftwareX 论文引用条目

## 适用场景

- 机器学习流水线中监测预测性能随时间的退化
- 对比训练与推理数据分布差异以发现数据漂移
- 在流式场景中增量检测概念漂移

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L39: Frouros is a Python library for drift detection in machine learning systems that provides a combination of classica
> L269: Unlike other libraries that in addition to provide drift detection algorithms, include other functionalities such 
> L276: detection in machine learning pipelines:

## 星数曲线

```mermaid
xychart-beta
    title "IFCA-Advanced-Computing/frouros 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-26", "2026-12-12", "2026-12-17"]
    y-axis "stars" 259 --> 264
    line [260, 261, 262, 263, 263]
```

2026-11-18 260 → 2026-12-17 263（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f2f1fd745742` · [字段定义](../../DATASET.md)*
