# nagi-studio/nagi-bench

⭐ 85 · HTML · MIT · 推送 2026-11-30 · [GitHub](https://github.com/nagi-studio/nagi-bench) · [官网](http://bench.nagi.fun/) · 组织维护 · 中文 README

**面向 LLM 用户与开发者的模型×Harness 同题盲评案例集**

NAGI STUDIO 维护的 LLM 测评案例集：以固定提示词为题，让「模型 × Harness × 思考配额」组合一次生成、不许返工，产出可运行作品（HTML/SVG/React 项目等）并排展示。评测单位定义为 Agent（模型权重加上 Codex CLI、Cursor 等运行环境）。站点提供匿名 Arena 盲评投票与 Bradley-Terry 社区榜单；本仓库仅含案例定义、产出文件与登记 JSON，站点与投票后端在私有仓库，部署于 Cloudflare Pages。贡献只加两类文件，CI 自动校验。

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

- 六个固定提示词案例，覆盖单文件 HTML、SVG、React+three.js 等产出形态
- 测评单位为 Agent=模型×Harness×思考配额，Registry 表由脚本与 CI 自动生成
- Arena 匿名盲评投票，按 Bradley-Terry 评分排名，Turnstile 防刷
- 贡献无需改代码，bun scripts/validate-data.ts 本地自检后提 PR

## 适用场景

- 对比不同模型在同一道生成题上的实际产出
- 查看模型在不同 Harness（Claude Code/Cursor 等）下的表现差异
- 提交自己模型×Harness 组合的产出进入社区榜单

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: NAGI STUDIO 的 LLM 测评案例集：把「模型 × Harness × 思考配额」组合放进同一道题，并排对比它们交出的可运行作品，再交给大家匿名盲评。
> L70: > 模型只是权重，套上运行环境才成为一个能干活的智能体（Agent）。**本仓库的测评单位就是一个 Agent。**

## 星数曲线

```mermaid
xychart-beta
    title "nagi-studio/nagi-bench 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 71 --> 86
    line [77, 72, 79, 78, 79, 80, 81, 83, 84, 85, 85]
```

2026-11-02 77 → 2026-12-05 85（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b353cbed51c6` · [字段定义](../../DATASET.md)*
