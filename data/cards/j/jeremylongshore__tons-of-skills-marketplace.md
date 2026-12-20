# jeremylongshore/tons-of-skills-marketplace

⭐ 3,002 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/jeremylongshore/tons-of-skills-marketplace) · [官网](https://tonsofskills.com) · 组织维护

**面向 Claude Code 用户的 agent 技能插件市场与 CLI 管理器**

由 intentsolutions.io LLC 运营的 agent 技能市场：仓库含 430 个目录插件、2,712 个去重技能，按 19 个类别组织，通过 Claude Code 内的 marketplace 命令或 npm 发布的 ccpi CLI 安装。工件分四类（canonical skill/generated adapter/first-party package/upstream mirror），外部插件镜像式托管并在内容锁文件中记录上游来源与许可；认证程序尚未启用。开发要求 Node.js ≥22.12.0 与 pnpm。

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

- 430 个目录插件、2,712 个去重技能，19 个类别
- ccpi CLI 支持 pnpm 全局安装与技能包安装
- 工件四类划分与镜像来源锁文件记录上游作者/许可/commit
- Claude Code 为已验证的 harness，其他 harness 待验证

## 适用场景

- 在 Claude Code 中一键添加整个技能插件市场
- 用 ccpi CLI 安装 devops-automation 等技能包
- 为外部插件贡献保留上游来源与许可的镜像

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A model-agnostic agent-skills platform.** The canonical layer is harness-free by construction; Claude Code is curr
> L24: Inside Claude Code, one command installs the whole marketplace:
> L33: pnpm add -g @intentsolutionsio/ccpi

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/tons-of-skills-marketplace 星数(近 24 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2925 --> 3009
    line [2932, 2935, 2941, 2945, 2948, 2952, 2953, 2957, 2959, 2964, 2965, 2971, 2974, 2976, 2980, 2989, 2990, 2989, 2991, 2992, 2994, 2996, 3001, 3002]
```

2026-11-21 2,932 → 2026-12-20 3,002（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `507055983445` · [字段定义](../../DATASET.md)*
