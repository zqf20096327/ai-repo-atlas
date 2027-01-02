# xiankuiwu/PIRL-4BEL

⭐ 19 · Python · 推送 2026-12-30 · [GitHub](https://github.com/xiankuiwu/PIRL-4BEL) · 个人维护 · 中文 README

**面向科研：物理信息可微策略梯度优化电动车快充策略**

基于 PyTorch 的论文复现仓库，实现面向电动车锂电池 deadline 约束快充的物理信息策略优化与多保真验证管线，分三个阶段：车辆不相交的电-热-电化学数字孪生构建、PI-DPG 可微策略优化、多保真验证。提供 Jupyter Notebook 用于交互执行与图表复现。依赖 Python>=3.9 与 PyTorch>=2.5（CPU），基准测试在单线程 CPU 上确定性运行。充电数据来自合作作者提供的车队遥测数据及已发表论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段端到端管线：数字孪生构建、PI-DPG 策略优化、多保真验证
- 提供 Jupyter Notebook 交互执行与图表复现
- 单线程 CPU 确定性执行计时与训练基准
- 声明完全可复现的实验管线

## 适用场景

- 复现论文中的物理信息强化学习快充优化实验
- 在自建数字孪生上验证充电策略
- 研究电-热-电化学耦合建模与可微策略优化方法

## 场景标签

`科研工具` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L14: This repository provides a fully reproducible, end-to-end physics-informed policy optimization and multi-fidelity v
> L17: 2. **Stage II — Physics-Informed Differentiable Policy Optimization (`PI-DPG`, `pirl_control_and_validation.py`)**

## 星数曲线

```mermaid
xychart-beta
    title "xiankuiwu/PIRL-4BEL 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 19
    line [10, 16, 18, 18]
```

2026-12-28 10 → 2027-01-02 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6d3fa0c4e756` · [字段定义](../../DATASET.md)*
