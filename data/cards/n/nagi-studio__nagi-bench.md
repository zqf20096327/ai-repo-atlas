# nagi-studio/nagi-bench

⭐ 94 · HTML · MIT · 推送 2026-12-22 · [GitHub](https://github.com/nagi-studio/nagi-bench) · [官网](http://bench.nagi.fun/) · 组织维护 · 中文 README

**LLM 生成力盲评榜单：同一提示词、不同 Agent 并排对比**

NAGI STUDIO 维护的 LLM 测评案例集，以「模型 × Harness × 思考配额」组合为一个 Agent 测评单位：六道固定提示词案例（单文件 HTML、SVG、React 3D、JS 智能体对战等）要求逐字使用、一次生成、不许返工，产出可运行工件在站点 bench.nagi.fun 匿名盲评，按 Bradley-Terry 评分生成社区榜单。贡献者不改代码，只需按目录放产出文件并登记 models/*.json，CI 自动校验；站点源码私有，本仓库是数据源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六道固定提示词案例，产出为可运行工件（HTML/SVG/React 项目）
- 以模型 × Harness × 思考配额为 Agent 单位，已测上百个组合
- Arena 匿名盲评 + Bradley-Terry 评分社区榜单，Turnstile 防刷
- 贡献流程只需添加产出文件与 JSON 登记，CI 自动校验

## 适用场景

- 对比不同模型与编码工具组合在同一定义型任务上的生成结果
- 参与社区盲评投票并查看排名榜单
- 为自己使用的模型/Harness 组合补充缺失案例产出

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: NAGI STUDIO 的 LLM 测评案例集：把「模型 × Harness × 思考配额」组合放进同一道题，并排对比它们交出的可运行作品，再交给大家匿名盲评。
> L66: - **社区榜单**：投满 3 票后解锁，按 Bradley-Terry 评分排名（与 LMSYS Chatbot Arena 同思路），「都不好」单独计入双败。投票汇入全站众包数据，有 Turnstile 防刷。
> L70: > 模型只是权重，套上运行环境才成为一个能干活的智能体（Agent）。**本仓库的测评单位就是一个 Agent。**

## 星数曲线

```mermaid
xychart-beta
    title "nagi-studio/nagi-bench 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 78 --> 95
    line [79, 80, 81, 83, 84, 85, 86, 88, 92, 93, 94, 94]
```

2026-11-24 79 → 2026-12-23 94（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b28491adf32b` · [字段定义](../../DATASET.md)*
