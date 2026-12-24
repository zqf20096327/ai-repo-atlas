# OliverHennhoefer/nonconform

⭐ 59 · Python · BSD-3-Clause · 推送 2026-12-08 · [GitHub](https://github.com/OliverHennhoefer/nonconform) · [官网](https://oliverhennhoefer.github.io/nonconform/) · 个人维护

**为异常检测器加统计保证的 Python 库：控制误报率**

对既有异常检测器（PyOD、scikit-learn 或自定义 Detector）的分数进行 conformal 校准，使阈值由用户可接受的错误率导出而非人为猜测；提供 FDR 控制选择、FPR/FDP 证书、基于可交换性鞅的流式变化点监控，以及加权 conformal、Mondrian 分组校准等工作流。需 Python 3.11+，pip 安装，附带文档、基准页面与配套论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 包装任意 PyOD/scikit-learn/自定义检测器，按目标 FDR 选择异常
- fpr_bounds/FDP 证书给出有限样本统计保证
- 流式监控：数据漂移时触发 Ville 报警
- 为 Claude Code 与 Codex 提供编码 agent 技能插件

## 适用场景

- 把现有检测器的 top-10% 粗糙阈值换成可控误报的校准阈值
- 对数据流持续监控分布漂移并触发报警
- 学术工作中需要有限样本保证的异常检测应用

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L20: anomalies there are. `nonconform` calibrates the scores of your existing detector
> L68: Any PyOD model, a recognized scikit-learn estimator, or a

## 星数曲线

```mermaid
xychart-beta
    title "OliverHennhoefer/nonconform 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-13", "2026-12-24"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-11-25 58 → 2026-12-24 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5cf9c818717c` · [字段定义](../../DATASET.md)*
