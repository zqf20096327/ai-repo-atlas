# jeremylongshore/tons-of-skills-marketplace

⭐ 2,992 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/jeremylongshore/tons-of-skills-marketplace) · [官网](https://tonsofskills.com) · 组织维护

**模型无关的 agent 技能市场平台，附带 ccpi 包管理器**

一个模型无关的 agent-skills 平台，规范层不含 harness，Claude Code 是当前经验证的原生 harness。收录 430 个目录插件、2,731 个市场可见技能，按 19 个类别组织；通过 /plugin marketplace add 命令或 ccpi CLI 安装。定义四类工件（规范技能、生成适配器、第一方包、上游镜像），镜像默认托管并记录上游作者、许可与固定 commit；认证计划（T0–T4）尚未启动。仓库脚手架为 MIT 许可，各插件保留自身许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 430 个目录插件、2,731 个技能、19 个类别，数量附复现命令
- ccpi CLI（npm 包 @intentsolutionsio/ccpi）安装插件包
- 四类工件划分：canonical / generated adapter / first-party / upstream mirror
- 外部插件镜像默认托管，content lockfile 记录上游来源与许可

## 适用场景

- 为 Claude Code 批量查找和安装 agent 技能插件
- 发布或贡献自己的技能插件到市场
- 按类别或任务场景浏览可用的 agent 插件目录

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A model-agnostic agent-skills platform.** The canonical layer is harness-free by construction; Claude Code is curr
> L55: |2,731|marketplace-visible skills (distinct)|`node -e "import('./scripts/corpus-resolver.mjs').then(m=>console.log(
> L33: pnpm add -g @intentsolutionsio/ccpi

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/tons-of-skills-marketplace 星数(近 22 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2918 --> 2997
    line [2924, 2925, 2926, 2932, 2935, 2941, 2945, 2948, 2952, 2953, 2957, 2959, 2964, 2965, 2971, 2974, 2976, 2980, 2989, 2990, 2989, 2991]
```

2026-11-15 2,924 → 2026-12-14 2,991（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `10e6a495543b` · [字段定义](../../DATASET.md)*
