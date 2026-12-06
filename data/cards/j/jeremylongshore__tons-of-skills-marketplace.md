# jeremylongshore/tons-of-skills-marketplace

⭐ 2,974 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/jeremylongshore/tons-of-skills-marketplace) · [官网](https://tonsofskills.com) · 组织维护

**模型无关的 agent 技能市场平台，含 ccpi 包管理器**

由 Intent Solutions 维护的 agent-skills 市场平台：包含 428 个编目插件、2,716 个技能、19 个分类，通过 ccpi CLI（npm 发布）或在 Claude Code 内以 marketplace 命令安装。仓库区分四类工件（canonical skill、生成 adapter、一方包、上游镜像），外部插件默认以镜像托管并锁定上游提交与许可。canonical 层不绑定特定 harness，Claude Code 为当前已验证的原生 harness。开发要求 Node.js >=22.12.0 与 pnpm >=9.15.9，认证计划尚未启动。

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

- 428 个编目插件、2,716 个技能，覆盖 19 个分类，计数附复现命令
- 四类工件区分：canonical skill / 生成 adapter / 一方包 / 上游镜像
- ccpi CLI 支持 npm 全局安装与技能包安装
- 外部插件镜像托管，内容 lockfile 记录上游作者、许可与提交

## 适用场景

- 在 Claude Code 中安装 DevOps 自动化等技能包
- 按分类或任务浏览并下载 agent 技能插件
- 向市场提交技能插件并通过 intake/review 标准

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A model-agnostic agent-skills platform.** The canonical layer is harness-free by construction; Claude Code is curr
> L22: ## Install
> L33: pnpm add -g @intentsolutionsio/ccpi

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/tons-of-skills-marketplace 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2858 --> 2984
    line [2868, 2909, 2911, 2915, 2916, 2918, 2922, 2924, 2925, 2926, 2932, 2935, 2941, 2945, 2948, 2952, 2953, 2957, 2959, 2964, 2965, 2971, 2974]
```

2026-11-06 2,868 → 2026-12-06 2,974（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `43f54961d4c7` · [字段定义](../../DATASET.md)*
