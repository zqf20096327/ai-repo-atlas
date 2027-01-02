# recogna-lab/opytimizer

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/recogna-lab/opytimizer) · [官网](https://recogna-lab.github.io/opytimizer/) · 组织维护

**为研究者与开发者提供元启发式优化算法的 Python 库**

Python 3.10+ 库，用于求解、比较与创建元启发式优化算法，覆盖进化算法、群体智能、概率模型、局部搜索、遗传编程与多目标优化等类别，内置 161 个基准测试问题与 6 种搜索空间。通过统一的 space-optimizer-function API 运行，按评估次数统一预算以便公平比较；用户可继承 Optimizer 类自定义算法。支持 NumPy/CPU 与可选的 CuPy/GPU 张量化运行，提供超体积等实验指标、绘图及导出 IOHprofiler，与 PyTorch、Scikit-Learn、TensorFlow 等库有调参集成示例。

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

- 内置 161 个基准问题（10 个套件，含 CEC 2017/2022、ZDT、DTLZ、WFG 等）
- 6 种搜索空间：实向量、布尔、网格、超复数、树与图
- CPU 与 GPU 双路径：NumPy 或 CuPy 张量化优化器
- 按评估次数统一预算的公平比较机制与实验工具（指标、callbacks、导出）

## 适用场景

- 无梯度目标函数的最小化求解
- 论文实验中在相同预算下公平比较多种优化算法
- 继承 Optimizer 类实现并测试自创算法
- 为 PyTorch/Scikit-Learn 等模型的超参数调优

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L22: Opytimizer is a Python library to **solve, compare and create** metaheuristics. It is made for those who need to op
> L59: - **CPU and GPU**: tensorized optimizers and benchmarks run on NumPy or CuPy, according to the `Environment`.

## 星数曲线

```mermaid
xychart-beta
    title "recogna-lab/opytimizer 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-04 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `bb1fe52398eb` · [字段定义](../../DATASET.md)*
