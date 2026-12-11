# Anri-Lombard/micrograd

⭐ 50 · Jupyter Notebook · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Anri-Lombard/micrograd) · 个人维护

**学习笔记仓库：从零跟随 Karpathy 讲座构建 micrograd 自动微分引擎**

作者学习 Andrej Karpathy「Neural Networks: Zero to Hero」系列第一讲 micrograd 后整理的学习笔记与代码。micrograd 是标量级自动微分引擎加小型神经网络库，本仓库收录带注释的 engine.py 与 nn.py、与有限差分核对梯度的测试脚本、两份讲座笔记本（含 Graphviz 计算图可视化、PyTorch 对照、MLP 梯度下降训练），以及逐节笔记。库本身纯 Python 无依赖，笔记本需 Jupyter、NumPy、Matplotlib、Graphviz 及 PyTorch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 标量自动微分 Value 类，支持 + - * / **、ReLU 与拓扑排序 backward()
- test_engine.py 用有限差分校验反向传播梯度
- 两份讲座笔记本覆盖手写/自动反向传播与 PyTorch 对照
- 库为纯 Python，无第三方依赖

## 适用场景

- 跟随 Karpathy 讲座学习反向传播与自动微分原理
- 用有限差分核验方式验证反向传播实现
- 通过 Graphviz 计算图可视化理解梯度计算流程

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: My study notes and code from working through Andrej Karpathy's micrograd lecture, the first video in his Neural Netw
> L16: |`Lectures/micrograd_lecture_first_half_roughly.ipynb`|Lecture notebook, part 1: derivatives, building `Value`, gra

## 星数曲线

```mermaid
xychart-beta
    title "Anri-Lombard/micrograd 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-22", "2026-12-11"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-11-12 49 → 2026-12-11 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `06de4e771111` · [字段定义](../../DATASET.md)*
