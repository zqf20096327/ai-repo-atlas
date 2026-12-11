# openreachtech/hora-boilerplate

⭐ 64 · JavaScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/openreachtech/hora-boilerplate) · [官网](https://openreach.tech/#hora) · 组织维护

**以规格驱动、由 Claude Code 逐特性构建 Web 应用的模板仓库**

Open Reach Tech 发布的模板仓库：克隆后不含应用代码，只承载规格（specs/）与 /hora 技能；/hora 从 renchan-boilerplate 与 furo-boilerplate-nuxt 拉取后端与前端仓库，按规格逐特性实现。每个特性经过 18 个检查点（规格→后端→前端→验收），验收通过才进入下一特性。流程含 /hora-spec（七阶段对话式写规格）、/hora-plan、/hora-setup、/hora-build、/hora-accept 五个技能，可中断续跑，规格未决事项写入 .hora/questions/。要求 Claude Code、Node.js ≥20.19.0 与 POSIX shell。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规格驱动开发：七个阶段的对话式规格编写，逐节审批
- 逐特性推进的 18 个检查点流程，含验收环节
- /hora 可重入：自动判断中断位置并续跑，未决问题写入 .hora/questions/
- 五个技能分工：spec/setup/plan/build/accept

## 适用场景

- 从一份需求描述出发，让 /hora 协助搭建 GraphQL + Nuxt Web 应用
- 在既有 renchan/furo 项目上按规格补齐实现（adopting 模式）
- 以对话方式与 AI 协商并逐节敲定软件规格

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: A template repository for building an application from a spec, driven by the `/hora` Claude Code skill.
> L82: **Either way, run `npm install` in the new repository before `/hora`. Without it there is no `/hora` to run.** This
> L148: `/hora` is an orchestrator. Five skills do the work:

## 星数曲线

```mermaid
xychart-beta
    title "openreachtech/hora-boilerplate 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-26", "2026-12-07", "2026-12-11"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-11-12 62 → 2026-12-11 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3cd173768a03` · [字段定义](../../DATASET.md)*
