# mohsenhariri/scorio

⭐ 32 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/mohsenhariri/scorio) · [官网](https://mohsenhariri.github.io/scorio/) · 组织维护

**给 LLM 评测者提供贝叶斯统计评估、比较与排名工具**

Scorio 是基于 Bayes@N 框架的 LLM 统计评估与排名工具集，输入 M×N 的多次尝试结果矩阵与评分权重向量，输出后验估计 mu 与不确定性 sigma，支持先验矩阵 R0。提供 Python（PyPI）、Julia、JavaScript/TypeScript 三种实现，并集成 EvalScope 与 Inspect AI 评测框架。随附 Scorio Trace/Lite/Math/GPQA 四个数据集及探索、评估、排名、聚合四类教程 notebook。要求 Python 3.10+/NumPy 2.0+ 或 Julia 1.6+/Node.js 18+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- bayes(R, w, R0) 返回后验估计 mu 与不确定性 sigma
- Python / Julia / JS-TS 三语言实现，均有文档站点
- 集成 EvalScope 与 Inspect AI 评测框架
- 附 Scorio Trace/Lite/Math/GPQA 数据集与教程 notebook

## 适用场景

- 对 LLM 在 MCQ/推理任务上的多次尝试结果做贝叶斯评估
- 在测试时扩展（多轮采样）设置下排名多个 LLM
- 复现 ICLR/ACL 论文中的评估与聚合方法

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L37: ## Integrations
> L134: #### `bayes(R, w, R0=None)`
> L165: If you use Scorio in your research, please cite the relevant papers:

## 星数曲线

```mermaid
xychart-beta
    title "mohsenhariri/scorio 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-12"]
    y-axis "stars" 23 --> 34
    line [24, 25, 27, 31, 32, 33, 32, 32]
```

2026-11-13 24 → 2026-12-12 32（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `77072a7bdfc8` · [字段定义](../../DATASET.md)*
