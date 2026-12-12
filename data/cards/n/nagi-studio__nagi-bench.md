# nagi-studio/nagi-bench

⭐ 86 · HTML · MIT · 推送 2026-12-11 · [GitHub](https://github.com/nagi-studio/nagi-bench) · [官网](http://bench.nagi.fun/) · 组织维护 · 中文 README

**面向社区的一次性生成 LLM 测评案例集：同提示词并排对比不同 Agent 产出**

NAGI STUDIO 维护的 LLM 测评案例数据仓库：以「模型 × Harness × 思考配额」为测评单位（Agent），对六个固定提示词案例（单文件 HTML、SVG、React 项目、3D 场景等）各做一次生成、不许返工，产出以可运行文件形式入库。站点提供 Arena 匿名盲评与按 Bradley-Terry 评分的社区榜单。贡献者无需改代码，按目录放置产出、登记 JSON 并通过 bun 脚本校验后提 PR；本仓库是站点数据源，站点源码在私有仓库。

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

- 六个固定提示词案例，产出为可运行文件并排对比
- 测评单位为 Agent = 模型 × Harness × 思考配额
- Arena 匿名盲评与 Bradley-Terry 社区榜单
- 贡献无需改代码，bun 脚本自动校验与生成 Registry 表

## 适用场景

- 想看同一段提示词在不同模型/Harness 组合下的生成结果
- 为某个模型组合补跑缺失的案例并提交产出
- 参与匿名投票影响社区榜单排名

## 场景标签

`模型评测` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6: NAGI STUDIO 的 LLM 测评案例集：把「模型 × Harness × 思考配额」组合放进同一道题，并排对比它们交出的可运行作品，再交给大家匿名盲评。
> L70: > 模型只是权重，套上运行环境才成为一个能干活的智能体（Agent）。**本仓库的测评单位就是一个 Agent。**
> L216: scripts/validate-data.ts                数据校验（CI 对每个 PR 自动执行）

## 星数曲线

```mermaid
xychart-beta
    title "nagi-studio/nagi-bench 星数(近 9 点)"
    x-axis ["2026-11-13", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12"]
    y-axis "stars" 77 --> 87
    line [78, 79, 80, 81, 83, 84, 85, 86, 86]
```

2026-11-13 78 → 2026-12-12 86（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c3e8a70f162c` · [字段定义](../../DATASET.md)*
