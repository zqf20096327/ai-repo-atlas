# temple-compute/pantheon

⭐ 12 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/temple-compute/pantheon) · [官网](https://templecompute.com) · 组织维护

**面向科研用户的 Horus Runtime 科学计算工作流集合**

为 Horus Runtime 提供的一组生产工作流仓库，覆盖药物发现、分子动力学、生物信息学、化学、材料等方向的 70+ 条多阶段流水线；每条工作流以 workflow.yaml 或 Python builder 定义，各阶段按声明自动路由到 HPC、云或本地集群，提供日志流式输出、失败重试与可追溯的 typed artifacts。包含 nf-core 与社区 Nextflow 管线的原生移植。部分工作流需 Terraform 目标与 Temple Compute OS，BioExcel 工作流依赖 conda 族工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 70+ 条工作流按药物发现/生物信息/化学/材料等类别组织
- 工作流阶段自动路由到 HPC、云或本地三种集群类型
- nf-core 与社区 Nextflow 管线的原生移植（同容器、同命令行、同资源）
- 提供日志流式输出、失败重试与 typed artifacts

## 适用场景

- 对 SMILES 文库做虚拟筛选与对接排名
- 运行 GROMACS/AMBER 蛋白质 MD 完整 setup 流程
- 在 Horus 上原生运行 nf-core 测序分析管线

## 场景标签

`工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L8: > Production-ready workflows for the **Horus Runtime**: materials properties, CFD, LLM training and fine-tuning, mol
> L16: - `workflow.yaml` or `run.py`: a plain Horus workflow definition or Python workflow builder
> L40: |W-01|Boltz-2 Virtual Screening|Screen a SMILES library against a protein sequence with Boltz-2 co-folding and affi

## 星数曲线

```mermaid
xychart-beta
    title "temple-compute/pantheon 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-28", "2027-01-02"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-04 11 → 2027-01-02 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b392d3beae85` · [字段定义](../../DATASET.md)*
