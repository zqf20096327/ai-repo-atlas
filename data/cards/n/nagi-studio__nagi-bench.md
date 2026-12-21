# nagi-studio/nagi-bench

⭐ 93 · HTML · MIT · 推送 2026-12-20 · [GitHub](https://github.com/nagi-studio/nagi-bench) · [官网](http://bench.nagi.fun/) · 组织维护 · 中文 README

**LLM 生成能力盲评案例集：同题对比不同 Agent 产出**

NAGI STUDIO 维护的 LLM 测评案例集：以 6 个固定提示词（cases.json）为题，要求各「模型 × Harness × 思考配额」组合逐字使用提示词、一次生成不许返工，产出可运行作品（单文件 HTML、SVG、React/Three.js 项目等）并以匿名 Arena 盲评投票，按 Bradley-Terry 评分生成社区榜单。本仓库是站点数据源，贡献者通过添加 outputs/ 产出文件与 models/*.json 登记文件提交 PR，CI 自动校验；站点与投票后端源码在私有仓库。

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

- 6 个固定提示词案例，产出含单文件 HTML、SVG、React 项目等可运行工件
- Arena 匿名盲评 + Bradley-Terry 评分榜单，Turnstile 防刷
- 测评单位为 Agent = 模型 × Harness × 思考配额，禁用插件/skill/MCP 保证可比性
- 贡献无需改代码：outputs/ 目录加产出 + models/*.json 登记，bun 脚本校验

## 适用场景

- 查看上百个模型×Harness 组合在同题下的生成作品
- 为自己的模型/Harness 提交产出参与社区盲评榜单
- 作为 AI Agent 参照 AGENTS.md 补充空缺案例

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: NAGI STUDIO 的 LLM 测评案例集：把「模型 × Harness × 思考配额」组合放进同一道题，并排对比它们交出的可运行作品，再交给大家匿名盲评。
> L64: - **Arena 盲评（默认）**：每个案例随机抽两份产出匿名对战，选 A / B / 都不好，投完票才揭晓身份。
> L70: > 模型只是权重，套上运行环境才成为一个能干活的智能体（Agent）。**本仓库的测评单位就是一个 Agent。**

## 星数曲线

```mermaid
xychart-beta
    title "nagi-studio/nagi-bench 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-21"]
    y-axis "stars" 77 --> 94
    line [78, 79, 80, 81, 83, 84, 85, 86, 88, 92, 93]
```

2026-11-22 78 → 2026-12-21 93（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `77b7d3a2f92d` · [字段定义](../../DATASET.md)*
