# jeremylongshore/tons-of-skills-marketplace

⭐ 3,011 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jeremylongshore/tons-of-skills-marketplace) · [官网](https://tonsofskills.com) · 组织维护

**面向 agent 用户的跨模型技能市场：433 插件、2645 技能**

一个模型无关的 agent-skills 平台，核心是无 harness 的规范技能层（canonical layer），由机器生成的适配器投影到具体 harness，Claude Code 为当前已验证的原生路径。规模以带复现命令的口径标注：433 个目录插件、2,645 个市场可见技能、19 个类别、378 个已发布 npm 包。附带 ccpi CLI 作包管理器，外部插件默认以镜像方式托管并在内容锁文件中固定上游来源、许可与提交。仓库脚手架为 MIT，各插件保留自身许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- harness-free 规范技能层 + 生成式适配器，四类工件明确区分来源
- 每个计数标注口径与可复现命令
- ccpi CLI 安装技能包（pnpm/npm 分发）
- 镜像托管记录上游作者、许可与固定提交

## 适用场景

- 在 Claude Code 中一键添加并浏览整个技能市场
- 按类别或任务场景查找并安装现成 agent 技能包
- 为外部插件做来源与许可溯源核查

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **A model-agnostic agent-skills platform.** The canonical layer is harness-free by construction; Claude Code is curr
> L54: |433|catalog plugins (catalog-entry cohort)|`node scripts/generate-readme-toc.mjs` over `marketplace.extended.json`
> L130: |**Canonical skill**|First-party, harness-free, the source of truth|No `.source.json` in its plugin directory|

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/tons-of-skills-marketplace 星数(近 24 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2948 --> 3016
    line [2953, 2957, 2959, 2964, 2965, 2971, 2974, 2976, 2980, 2989, 2990, 2989, 2991, 2992, 2994, 2996, 3001, 3002, 3003, 3005, 3009, 3010, 3011, 3011]
```

2026-11-29 2,953 → 2026-12-28 3,011（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `841beae35e3e` · [字段定义](../../DATASET.md)*
