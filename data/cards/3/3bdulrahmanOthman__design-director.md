# 3bdulrahmanOthman/design-director

⭐ 17 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/3bdulrahmanOthman/design-director) · [官网](https://design-director-six.vercel.app) · 个人维护

**给 AI agent 提供结构化设计创意指导流程的 agent skill**

Design Director 是一个 provider-neutral 的 agent skill，以 SKILL.md 为入口，为 AI agent 提供从意图理解、视觉方向确立、参考调研、视觉产出、评审到交付交接的结构化设计流程。工作流为动态图，简单编辑走直连路径，复杂工作走完整生命周期（Visual World→Creative Brief→CDIR 等）。不捆绑 provider 凭据、不选定宿主模型，能力取决于宿主暴露的工具与权限。通过 Skills CLI 安装，不是组件库、框架或 npm 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SKILL.md 格式的 agent skill，经 Skills CLI（npx skills add）安装
- 动态图工作流：意图→设计程序→视觉综合→评审→交付交接
- provider-neutral：不捆绑凭据、不选宿主模型、不覆盖宿主权限
- 支持界面、营销页、品牌系统、数据可视化、动效与 3D 等多类设计任务

## 适用场景

- 让 AI agent 按设计总监流程产出营销网站或产品界面
- 在保留现有品牌资产的前提下让 agent 基于截图/URL 做设计迭代
- 为设计产出准备含决策依据与验收证据的交付包

## 场景标签

 · 领域:设计/agent 工具

## 证据(README 行号)

> L7: A provider-neutral agent skill for turning product and creative intent into researched, art-directed, reviewed desig
> L13: Design Director is an **agent skill** that gives an AI agent a structured design-direction process. It helps the ag
> L76: The skill is provider-neutral. It does not bundle provider credentials, choose the host's model, manage billing, or

## 星数曲线

```mermaid
xychart-beta
    title "3bdulrahmanOthman/design-director 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4 --> 18
    line [5, 7, 8, 13, 14, 15, 16, 17, 17]
```

2026-12-04 5 → 2026-12-24 17（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c57c2cf43a07` · [字段定义](../../DATASET.md)*
