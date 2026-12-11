# SimplePhysics00/Evagents

⭐ 30 · C++ · 推送 2026-10-16 · [GitHub](https://github.com/SimplePhysics00/Evagents) · 个人维护

**用神经网络驱动智能体行为的自然选择模拟器**

面向 Windows 平台的自然选择模拟程序：世界中的简单智能体相互交互、进食、繁殖、死亡，其行为由神经网络根据感知输入（0-1）经迭代处理产生输出（0-1）来决定。后代复制亲代性状并带突变几率，通过增删连接、改权重偏置等方式变异，形成随时间演化的种群。使用 OpenMP 利用多核加速，OpenGL+GLUI 绘制界面，需自行编译源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 神经网络作为智能体大脑处理感知输入并输出行为
- 性状复制加突变的自然选择机制
- 支持增删连接、改权重/偏置/阻尼的神经结构变异
- OpenMP 多核加速与 OpenGL+GLUI 界面

## 适用场景

- 观察智能体种群在模拟环境中的演化过程
- 研究竞争与合作行为的自组织涌现
- 修改源码实验不同的神经网络结构变异

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: Evagents is a "natural" selection simulator written for Windows platforms. The program contains a world wherein sim
> L12: things, using neural nets to calculate their responses to stimuli. Each agent has a huge number of features availab
> L17: neural network with features of Connection-Positive, Dampened, Recurrent, Additive, Weighted, Sigmoid-processed

## 星数曲线

```mermaid
xychart-beta
    title "SimplePhysics00/Evagents 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-03 30 → 2026-12-11 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `279b3e823e4d` · [字段定义](../../DATASET.md)*
