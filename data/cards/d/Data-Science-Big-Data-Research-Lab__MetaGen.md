# Data-Science-Big-Data-Research-Lab/MetaGen

⭐ 33 · Python · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/Data-Science-Big-Data-Research-Lab/MetaGen) · [官网](https://pymetagen.readthedocs.io/) · 组织维护

**为研究者与开发者提供元启发式开发与超参数优化的框架**

MetaGen 是一个用于开发元启发式算法和对机器学习/深度学习模型做超参数优化的 Python 框架。框架提供基类（运行循环、精英保留、回调），用户实现三个方法即可自定义算法；搜索空间支持整数、实数、类别、排列、子组、变长结构及条件变量。内置随机搜索、爬山法、禁忌搜索、模拟退火、遗传/模因算法、TPE、贝叶斯优化等算法；支持 seed 可复现、checkpoint 断点续跑、Ray 分布式执行、TensorBoard 记录、HTML/PDF 报告，并附 TriGen 三聚类工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 元启发式开发基类：实现三个方法即可获得运行循环、精英保留与分布式执行
- 搜索空间覆盖整数/实数/类别/排列/子集/变长结构与条件变量
- checkpoint 断点续跑与 seed 控制的可复现运行（含 Ray worker）
- 运行历史 JSON Lines 输出、TensorBoard 图形跟踪与 HTML/PDF 报告

## 适用场景

- 为机器学习或深度学习模型做架构与超参数搜索
- 在 Ray 集群上分布式运行元启发式优化任务
- 按论文口径复现算法并对比多个运行的收敛曲线
- 在三维数据（如基因×条件×时间）中搜索三聚类

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L1: # MetaGen: A Framework for Metaheuristic Development and Hyperparameter Optimization
> L12: MetaGen simplifies the development of **metaheuristics** and the **optimization of hyperparameters** in **machine l
> L20: ✔ **Seamless Integration** – Compatible with `scikit-learn`, `tensorflow`, `pytorch`, and other ML libraries.

## 星数曲线

```mermaid
xychart-beta
    title "Data-Science-Big-Data-Research-Lab/MetaGen 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-11 33 → 2026-12-10 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `15958639ce7d` · [字段定义](../../DATASET.md)*
