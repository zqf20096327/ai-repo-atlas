# synthetic-sciences/openscience

⭐ 4,535 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/synthetic-sciences/openscience) · [官网](https://openscience.sh) · 组织维护

**面向科研人员的开源 AI 研究代理工作台**

OpenScience 是一个科学研究代理及配套工作台：用户用自然语言描述任务，代理规划步骤、检索文献、编写并运行代码与实验、产出可核查的结果，全程留下可追溯的执行记录。提供桌面应用、浏览器工作区和 CLI 三种形态，运行在本地并访问本机文件。内置数百个覆盖生物、化学、物理、ML 领域的技能，连接 ChEMBL、UniProt、PubMed、arXiv 等数据库；主代理可将任务分派给并行 worker。模型接入支持自有 API key、本地模型或 Ace 按量付费。支持 Modal/SSH/Slurm 等远程计算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每步操作可见：思考、检索、执行与产出全程留痕
- Shell、Python/R 内核、带显式授权的文件系统与远程计算
- 数百个内置科学技能及 ChEMBL/UniProt/PubMed/arXiv 连接器
- 主代理可将限定任务并行分派给多个 worker

## 适用场景

- 让代理检索文献、比对结论并保存带引用的证据
- 检查数据质量问题并生成可复现的报告与图表
- 约定断言与预算后复现他人实验结果
- 通过 Slurm/PBS 集群或 Modal 运行长时 GPU 任务

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **The open-source AI workbench for scientific research.**
> L5: Give it a goal. It reads the literature, writes and runs the code, runs the experiments, and writes up what it found
> L18: OpenScience is a research agent with a workbench around it. You describe the task in plain language; it plans, gath

## 星数曲线

```mermaid
xychart-beta
    title "synthetic-sciences/openscience 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4462 --> 4541
    line [4468, 4472, 4476, 4483, 4492, 4495, 4496, 4499, 4501, 4508, 4509, 4493, 4494, 4495, 4498, 4502, 4506, 4509, 4512, 4516, 4519, 4522, 4530, 4533, 4535, 4535]
```

2026-12-04 4,468 → 2027-01-02 4,535（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cad50948deba` · [字段定义](../../DATASET.md)*
