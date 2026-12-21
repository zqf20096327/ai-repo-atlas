# snad-space/coniferest

⭐ 18 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/snad-space/coniferest) · [官网](https://coniferest.snad.space) · 组织维护

**天文学家做主动异常检测的隔离森林 Python 包**

SNAD 合作组维护的主动异常检测 Python 包，包含三个模型：基于 Rust 与多线程重实现、训练与评分性能更好的 scikit-learn 隔离森林；重实现的主动异常检测算法 AADForest；以及自研的基于树过滤思想的主动学习模型 PineForest。以 pip 从 PyPI 安装，为 Linux/macOS/Windows 提供二进制 wheel，无需构建期依赖；其他平台或开发版可克隆源码安装。文档提供 Tutorial，学术论文发表于 Astronomy and Computing。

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

- Rust 多线程重实现的隔离森林，训练与评分性能更好
- AADForest 主动异常检测算法重实现
- 自研 PineForest 主动学习模型（树过滤）
- Linux/macOS/Windows 提供二进制 wheel

## 适用场景

- 对天体测光数据做异常检测
- 通过交互式主动学习挑选异常样本
- 替代 scikit-learn 隔离森林做大规模评分

## 场景标签

 · 领域:科学计算/机器学习

## 证据(README 行号)

> L9: Package for active anomaly detection with isolation forests, made by SNAD collaboration.
> L12: * `IsolationForest` - reimplementation of scikit-learn's isolation forest with much better training and scoring per

## 星数曲线

```mermaid
xychart-beta
    title "snad-space/coniferest 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-22 18 → 2026-12-21 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `36e6d7565118` · [字段定义](../../DATASET.md)*
