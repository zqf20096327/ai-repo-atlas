# jeremylongshore/tons-of-skills-marketplace

⭐ 2,989 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/jeremylongshore/tons-of-skills-marketplace) · [官网](https://tonsofskills.com) · 组织维护

**面向 agent 的技能插件市场：428 插件、2716 技能与 ccpi CLI**

由 intentsolutions.io LLC 运营的模型无关 agent 技能市场，收录 428 个目录插件、2,716 个去重技能、355 个 agent 定义，按 19 个类别组织。核心机制包括：无 harness 依赖的规范技能层（canonical layer）、机器生成的适配器（Claude Code 为当前唯一经验证的原生 harness）、镜像默认的外部插件托管（记录上游作者/许可/锁定 commit）。安装方式为 Claude Code 内一条 marketplace 命令，或通过 npm 发布的 ccpi CLI 安装技能包。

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

- 428 个目录插件、2,716 个去重技能、19 个类别，每项计数附可复现命令
- ccpi CLI 通过 npm 全局安装，可一键安装技能包（如 devops-automation-pack）
- 规范技能层 harness-free，生成适配器与上游镜像分离为四类工件
- 镜像默认托管：上游作者、许可与锁定 commit 记录在镜像内

## 适用场景

- 在 Claude Code 中一键接入插件市场并安装技能包
- 按类别或按任务浏览和下载 agent 技能合集
- 为自研 agent harness 评估接入规范技能层的路径

## 场景标签

 · 领域:开发者工具/LLM 生态

## 证据(README 行号)

> L7: **A model-agnostic agent-skills platform.** The canonical layer is harness-free by construction; Claude Code is curr
> L55: |2,716|marketplace-visible skills (distinct)|`node -e "import('./scripts/corpus-resolver.mjs').then(m=>console.log(

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/tons-of-skills-marketplace 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2909 --> 2996
    line [2916, 2918, 2922, 2924, 2925, 2926, 2932, 2935, 2941, 2945, 2948, 2952, 2953, 2957, 2959, 2964, 2965, 2971, 2974, 2976, 2980, 2989, 2989]
```

2026-11-12 2,916 → 2026-12-11 2,989（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a4a18eebc21f` · [字段定义](../../DATASET.md)*
