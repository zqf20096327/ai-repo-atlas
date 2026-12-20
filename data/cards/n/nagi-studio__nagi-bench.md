# nagi-studio/nagi-bench

⭐ 92 · HTML · MIT · 推送 2026-12-19 · [GitHub](https://github.com/nagi-studio/nagi-bench) · [官网](http://bench.nagi.fun/) · 组织维护 · 中文 README

**同题提示词下对比不同模型×Harness 产出的 LLM 测评案例集**

NAGI STUDIO 维护的 LLM 测评案例集：定义六个固定提示词案例（单文件 HTML、SVG、React 3D 射击、JS 智能体对战等），上百个「模型 × Harness × 思考配额」组合按逐字提示词一次生成产出，产出以文件形式存放于仓库并经 CI 校验；站点提供匿名盲评与 Bradley-Terry 评分社区榜单。贡献者无需改代码，只需添加产出文件与 JSON 登记文件。站点后端源码为私有仓库，本仓库是其数据源。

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

- 六个固定提示词案例，产出为可直接运行的单文件 HTML/SVG/React 项目
- 测评单位为 Agent = 模型 × Harness × 思考配额，组合登记于 models/*.json
- 匿名盲评 + Bradley-Terry 评分社区榜单，Turnstile 防刷
- 贡献流程只需添加产出与 JSON 登记，CI 自动校验并同步站点

## 适用场景

- 查看同一提示词下不同模型与 Harness 的可运行作品对比
- 参与匿名盲评投票并查看社区榜单
- 按贡献流程为自己的模型×Harness 组合提交产出

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: NAGI STUDIO 的 LLM 测评案例集：把「模型 × Harness × 思考配额」组合放进同一道题，并排对比它们交出的可运行作品，再交给大家匿名盲评。
> L60: > 完整提示词见 `cases.json`。
> L231: 站点与投票后端的源码在私有仓库 `nagi-bench-site` 中，部署于 Cloudflare Pages；本仓库是站点的数据源。

## 星数曲线

```mermaid
xychart-beta
    title "nagi-studio/nagi-bench 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-20"]
    y-axis "stars" 77 --> 93
    line [78, 79, 80, 81, 83, 84, 85, 86, 88, 92, 92]
```

2026-11-21 78 → 2026-12-20 92（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c8d13c4b0d74` · [字段定义](../../DATASET.md)*
