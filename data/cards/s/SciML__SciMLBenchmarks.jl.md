# SciML/SciMLBenchmarks.jl

⭐ 348 · Julia · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SciML/SciMLBenchmarks.jl) · [官网](https://docs.sciml.ai/SciMLBenchmarksOutput/stable/) · 组织维护

**科学机器学习与微分方程求解器的开源基准套件**

SciMLBenchmarks.jl 以网页、PDF 和 notebook 形式发布 SciML 生态的基准测试，覆盖方程求解器实现、参数估计/反问题的速度与鲁棒性对比、universal differential equations 与 neural ODE 训练、PINN 训练、代理模型（DeepONet、FNO 等）比较。每个基准记录计算设备与包版本以支持复现，通过 self-hosted GitHub Actions runner（CPU 与 GPU 两种配置）运行并发布到 docs.sciml.ai；面向科学与机器学习研究者及求解器开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 ODE/SDE/DDE、参数估计、neural ODE、PINN、神经算子等多类基准
- 以 work-precision 图量化速度与误差权衡
- 提供 Jupyter 交互式 notebook 本地生成命令
- CI 配置支持 CPU 与 2x Tesla V100 GPU 两种 runner

## 适用场景

- 为数值微分方程求解器的选择查找性能对比
- 复现或扩展 SciML 基准并提交 PR
- 对比不同语言（Julia/Python/MATLAB/R）求解器实现

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L11: SciMLBenchmarks.jl holds webpages, pdfs, and notebooks showing the benchmarks
> L20: The SciML Bench suite is made to be a comprehensive open source benchmark from the ground up, covering the methods 
> L16: - Training universal differential equations (and subsets like neural ODEs)
> L17: - Training of physics-informed neural networks (PINNs)

## 星数曲线

```mermaid
xychart-beta
    title "SciML/SciMLBenchmarks.jl 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-28", "2026-12-13", "2026-12-18"]
    y-axis "stars" 347 --> 350
    line [349, 348, 349, 348, 348]
```

2026-11-19 349 → 2026-12-18 348（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b3428036e0ad` · [字段定义](../../DATASET.md)*
