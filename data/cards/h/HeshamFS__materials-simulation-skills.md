# HeshamFS/materials-simulation-skills

⭐ 100 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/HeshamFS/materials-simulation-skills) · [官网](https://heshamfs.github.io/materials-simulation-skills/) · 个人维护

**为 AI 编程 agent 提供计算材料学数值模拟的技能包**

遵循 Agent Skills 标准的技能集合：26 个技能分 8 类，覆盖数值稳定性检查（Courant 数）、线性/非线性求解器选择、网格划分、收敛性研究、不确定性量化、HPC 作业脚本生成（SLURM/PBS）与 FAIR 数据打包等。每个技能是指令加经过测试的小脚本，agent 可自主调用并以用户数据运行得出结果。通过 pip 提供 mss CLI，支持按 agent 安装 bundle 或作为 Claude Code 插件；脚本在 CI 中于 Python 3.10-3.12、三平台测试，文档数值经 eval 断言核对。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个技能、8 个类别，含数值稳定性、求解器、网格、收敛、HPC 工作流
- 技能由指令加实测脚本构成，脚本可在 CI 三平台运行验证
- mss CLI 可按 agent 安装技能 bundle（如 verification-and-validation）
- 文档中的示例数值经 115 个 eval 用例断言核对

## 适用场景

- 让 agent 检查时间步长的数值稳定性（Courant 数）
- 诊断 GMRES 求解停滞并选择预条件子
- 生成 SLURM/PBS 作业脚本并排查集群作业失败
- 将模拟输入输出打包为可复现的 FAIR 数据集

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3:  Materials Simulation Skills. Give your AI coding agent tested Python tools for computational materials science.
> L16:  Agent Skills standard
> L79: **26 skills** in 8 categories. Select one to see what it does, with real commands and outputs.

## 星数曲线

```mermaid
xychart-beta
    title "HeshamFS/materials-simulation-skills 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-30", "2027-01-01"]
    y-axis "stars" 95 --> 101
    line [96, 97, 98, 99, 100, 100]
```

2026-12-03 96 → 2027-01-01 100（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `db2ec2927282` · [字段定义](../../DATASET.md)*
