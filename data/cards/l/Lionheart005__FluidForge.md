# Lionheart005/FluidForge

⭐ 22 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Lionheart005/FluidForge) · 个人维护 · 中文 README

**面向研究者的代码化几何 CFD 优化框架，输出可打印 STL**

以 C# 编写的参数化形状描述与自动优化框架：用户在代码中定义几何参数、目标函数与约束，框架通过闭环流程（参数提议→几何生成→网格划分→CFD/FEM 仿真→评估）迭代寻找最优设计，并直接导出可 3D 打印的 .stl 模型。几何内核为 PicoGK/Planar2D，仿真通过适配器调用 OpenFOAM、SU2、CalculiX 等开源求解器，优化器含内置贝叶斯优化与 Python 侧 BoTorch/pymoo。定位为小团队与研究人员的开源平台；不自带求解器，且框架与外部 AI 编码代理（Control Room）协作编写几何代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 闭环优化：参数提议→几何生成→网格→仿真→评估，输出可打印 .stl
- 模块化可替换：几何内核、求解器（OpenFOAM/SU2/CalculiX）与优化算法均可插拔
- 内置 C# 贝叶斯优化（单目标 EI 与多目标 ParEGO）及 Python 侧 BoTorch/pymoo
-  vascular 路由引擎生成绕障分支流道，支持免内支撑 3D 打印

## 适用场景

- 自动优化翼型或外形的风阻/体积比并导出打印模型
- 设计分液到 20 个出口的有机分支流道网络
- 结合 CFD 压力场做线性静力 FEM 结构校核
- 小团队以算法化设计替代逐点 CAD 建模流程

## 场景标签

`工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L11: There are no artificial limits on the number of parameters, the objective function, model complexity, runtime, or c
> L75: FluidForge serves primarily as an orchestrator and interface between the individual components, while also shipping

## 星数曲线

```mermaid
xychart-beta
    title "Lionheart005/FluidForge 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-21", "2026-12-27", "2026-12-29"]
    y-axis "stars" 9 --> 23
    line [10, 18, 19, 20, 21, 22, 22]
```

2026-12-07 10 → 2026-12-29 22（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `6036a8a940ea` · [字段定义](../../DATASET.md)*
