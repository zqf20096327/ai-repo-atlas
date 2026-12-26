# jeremylongshore/tons-of-skills-marketplace

⭐ 3,010 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/jeremylongshore/tons-of-skills-marketplace) · [官网](https://tonsofskills.com) · 组织维护

**面向 agent 开发者的模型无关技能市场（ccpi 包管理器）**

模型无关的 agent 技能市场，包含 433 个目录插件、2,671 个去重技能、19 个类别；通过 Claude Code 插件市场一条命令安装，或用 pnpm 安装 ccpi CLI 后按包安装技能。仓库区分四类工件（canonical skill、generated adapter、first-party package、upstream mirror），外部插件默认镜像托管并记录上游来源；认证体系尚未上线，商业主体为 intentsolutions.io LLC。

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

- ccpi CLI 支持按包安装技能（如 devops-automation-pack）
- 433 个目录插件、2,671 个技能、19 个类别，计数附复现命令
- canonical 层不绑定 harness，Claude Code 为已验证原生 harness
- 外部插件 mirror-by-default 托管，来源与许可记录在镜像中

## 适用场景

- 为 Claude Code 批量安装技能与插件包
- 按类别浏览和检索 agent 技能市场目录
- 发布或贡献自己的技能插件到公开市场

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A model-agnostic agent-skills platform.** The canonical layer is harness-free by construction; Claude Code is curr
> L27: /plugin marketplace add jeremylongshore/claude-code-plugins
> L33: pnpm add -g @intentsolutionsio/ccpi

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/tons-of-skills-marketplace 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2947 --> 3015
    line [2952, 2953, 2957, 2959, 2964, 2965, 2971, 2974, 2976, 2980, 2989, 2990, 2989, 2991, 2992, 2994, 2996, 3001, 3002, 3003, 3005, 3009, 3010]
```

2026-11-27 2,952 → 2026-12-26 3,010（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d68cffb510f9` · [字段定义](../../DATASET.md)*
