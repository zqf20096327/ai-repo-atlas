# SciML/SciMLBenchmarks.jl

⭐ 348 · Julia · MIT · 推送 2026-12-25 · [GitHub](https://github.com/SciML/SciMLBenchmarks.jl) · [官网](https://docs.sciml.ai/SciMLBenchmarksOutput/stable/) · 组织维护

**科学机器学习与微分方程求解器的开源基准套件**

SciML 生态的基准项目，托管展示基准结果的网页、PDF 与 notebook：覆盖方程求解器实现、参数估计/反问题的速度与鲁棒性对比、通用微分方程与神经 ODE 训练、PINN 训练、代理模型（RBF、DeepONet、FNO）对比等。基准强调可复现，记录计算设备与包版本；结果发布在 docs.sciml.ai/SciMLBenchmarksOutput，可用 Julia Pkg 安装生成交互式 notebook，基准在自托管 GitHub Actions runner（含 AMD EPYC CPU 与 V100 GPU）上运行。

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

- 覆盖 ODE/SDE/DDE 及参数估计、PINN、神经算子等多类基准
- 结果以 PDF、markdown、HTML 静态输出并在线发布
- Julia Pkg 安装并生成可交互 notebook
- 自托管 CI 含 CPU 与 2x Tesla V100 GPU runner

## 适用场景

- 为微分方程求解器选型查看 work-precision 对比结果
- 复现或补充 SciML 基准并提交改进代码
- 查看 PINN/神经 ODE 在 GPU 上的基准表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: SciMLBenchmarks.jl holds webpages, pdfs, and notebooks showing the benchmarks
> L14: - Benchmarks of equation solver implementations
> L20: The SciML Bench suite is made to be a comprehensive open source benchmark from the ground up, covering the methods 

## 星数曲线

```mermaid
xychart-beta
    title "SciML/SciMLBenchmarks.jl 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-13", "2026-12-26"]
    y-axis "stars" 347 --> 350
    line [348, 349, 348, 348]
```

2026-11-27 348 → 2026-12-26 348（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3ec5b683af17` · [字段定义](../../DATASET.md)*
