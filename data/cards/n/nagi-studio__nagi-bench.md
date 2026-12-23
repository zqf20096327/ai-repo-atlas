# nagi-studio/nagi-bench

⭐ 94 · HTML · MIT · 推送 2026-12-22 · [GitHub](https://github.com/nagi-studio/nagi-bench) · [官网](http://bench.nagi.fun/) · 组织维护 · 中文 README

**面向社区的 LLM 生成能力盲评案例集与榜单数据源**

NAGI STUDIO 维护的 LLM 测评案例集：以固定提示词让「模型 × Harness × 思考配额」组合一次生成可运行产出（HTML/SVG/React 项目），经匿名盲评并按 Bradley-Terry 评分生成社区榜单。本仓库是站点数据源，包含 cases.json 案例定义、models/*.json 组合登记与 outputs 产出文件；贡献者不改代码，只需加产出与登记文件，CI 自动校验并重建站点。站点与投票后端源码在私有仓库。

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

- 六个固定提示词案例，产出为可运行作品（单文件 HTML、SVG、React 项目等）
- 测评单位为 Agent = 模型 × Harness × 思考配额，Registry 表由脚本自动生成
- Arena 匿名盲评，Bradley-Terry 评分排名，Turnstile 防刷
- 贡献无需改代码，bun 脚本本地校验后提 PR

## 适用场景

- 对比同一提示词下不同模型与运行环境的生成产出
- 参与社区盲评投票并查看模型榜单
- 为自己的模型/Harness 组合提交生成案例补充产出

## 场景标签

`模型评测` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6: NAGI STUDIO 的 LLM 测评案例集：把「模型 × Harness × 思考配额」组合放进同一道题，并排对比它们交出的可运行作品，再交给大家匿名盲评。
> L60: > 完整提示词见 `cases.json`。
> L233: 站点与投票后端的源码在私有仓库 `nagi-bench-site` 中，部署于 Cloudflare Pages；本仓库是站点的数据源。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9a201cd4c585` · [字段定义](../../DATASET.md)*
