# liuzy0708/Awesome-OL

⭐ 27 · Python · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/liuzy0708/Awesome-OL) · 组织维护 · 中文 README

**在线学习/在线主动学习/在线半监督方法工具包**

面向数据流场景的 Python 工具包，收录在线主动学习策略（CogDQS、DSA-AI 等）、在线半监督与监督分类器、在线回归模型及漂移检测器（DDM、KSWIN 等）。通过 Conda 环境安装，提供 Jupyter notebook 演示，可自选框架、数据集、分类器与超参数运行，输出混淆矩阵、精度曲线 GIF 等可视化并保存日志。由清华大学自动化系 THUFDD 课题组维护，数据集以 CSV 形式随仓库提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录多种 OAL 策略、OSSL/监督分类器与在线回归模型
- 内置 DDM/EDDM/KSWIN/PageHinkley 漂移检测器
- notebook 演示支持自选组件与可视化输出
- utils.py 提供分类器与策略的组合扩展接口

## 适用场景

- 在概念漂移数据流上运行和对比在线学习分类器
- 对不平衡漂移流执行在线主动学习标注策略实验
- 生成混淆矩阵与精度曲线 GIF 用于实验结果展示

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: Welcome to **Awesome-OL**, your comprehensive toolkit for **online learning strategies and classifiers**. This repo
> L145: - In the project root directory, locate the file `classify.ipynb`, `regression.ipynb`, `drift_detection`. Within t

## 星数曲线

```mermaid
xychart-beta
    title "liuzy0708/Awesome-OL 星数(近 2 点)"
    x-axis ["2026-12-25", "2027-01-02"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-25 27 → 2027-01-02 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0ad72a8d2a0e` · [字段定义](../../DATASET.md)*
