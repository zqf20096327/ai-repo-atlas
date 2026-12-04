# hanssmail/quantQ

⭐ 102 · q · GPL-3.0 · 推送 2026-11-04 · [GitHub](https://github.com/hanssmail/quantQ) · 组织维护

**kdb+/q 机器学习与大数据图书配套代码库**

Novotny 等人《Machine Learning and Big Data with kdb+/q》一书的官方代码库，提供 quantQ.q 库，按章节命名约定组织为多个命名空间。除书中内容外，还扩展了数学函数、生物统计、优化、生物信息学序列比对、深度神经网络、SVM、泊松回归、量子计算演示、拓扑数据分析、Hopfield 网络、技术分析等模块。v2.0 添加 854 个单元测试并修复多处缺陷。运行需 q 环境，通过 `q quantQ.q -p 5000` 启动。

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

- 按图书章节组织的 .q 命名空间库，可在 q 进程中加载运行
- v2.0 含 854 个单元测试，运行 `q tests/runAll.q` 验证
- 书中示例的勘误（errata）与仓库修复同步记录
- 扩展模块覆盖 TDA、DTW、Needleman-Wunsch 序列比对、MEB bootstrap 等

## 适用场景

- 跟随该书学习 kdb+/q 下的机器学习实现
- 在 q 环境中直接调用神经网络、SVM、时序计量等函数
- 对非平稳时间序列做最大熵块 bootstrap

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: The repository for the Machine Learning and Big Data with kdb+/q book by Novotny et al.
> L70: We have added deep neural networks. The features implemented include the dropout, batches, and different functional
> L78: We have added the Support Vector Machine for binary classification using the Soft Margin and Stochastic Gradient De

## 星数曲线

```mermaid
xychart-beta
    title "hanssmail/quantQ 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-29", "2026-12-04"]
    y-axis "stars" 100 --> 103
    line [101, 102, 102]
```

2026-11-01 101 → 2026-12-04 102（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `d352aeebe132` · [字段定义](../../DATASET.md)*
