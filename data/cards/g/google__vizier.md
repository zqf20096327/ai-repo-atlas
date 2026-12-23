# google/vizier

⭐ 1,686 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/google/vizier) · [官网](https://oss-vizier.readthedocs.io) · 组织维护

**面向研究者的黑盒与超参数优化 Python 服务**

基于 Google 内部 Vizier 服务开源的 Python 黑盒优化与超参数调优系统，采用分布式客户端-服务端架构，可搭建多客户端服务。接口分为三部分：用户 API 用于优化黑盒目标并支持分布式设置，开发者 API 用于实现新优化算法供研究与服务托管，基准 API 提供目标函数与算法比较方法。另含基于 Tensorflow Probability/Flax 的贝叶斯优化与基于 PyGlove 的大规模进化实验高级接口。以 pip 包分发，要求 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分布式客户端-服务端架构，支持多客户端调优
- 三类 API：用户/开发者/基准测试
- JAX 实现的贝叶斯优化器作为默认调优路径
- PyGlove 集成支持大规模进化实验与程序搜索

## 适用场景

- 为深度学习模型超参数搜索搭建分布式调优服务
- 实现并托管新的优化算法进行研究
- 用内置基准函数集合对比不同优化算法

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: OSS Vizier is a Python-based service for black-box optimization and research, based on Google Vizier, one of the fi
> L38: * **User API:** Allows a user to optimize their blackbox objective and optionally setup a server for distributed mu
> L40: * **Benchmarking API:** A wide collection of objective functions and methods to benchmark and compare algorithms.

## 星数曲线

```mermaid
xychart-beta
    title "google/vizier 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1678 --> 1687
    line [1679, 1680, 1681, 1682, 1684, 1685, 1686, 1685, 1684, 1685, 1686, 1685, 1686, 1686]
```

2026-11-24 1,679 → 2026-12-23 1,686（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `820a5065df7b` · [字段定义](../../DATASET.md)*
