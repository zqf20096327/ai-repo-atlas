# jeremylongshore/tons-of-skills-marketplace

⭐ 2,996 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/jeremylongshore/tons-of-skills-marketplace) · [官网](https://tonsofskills.com) · 组织维护

**面向 agent 开发者的模型无关技能市场，含 ccpi 包管理器**

Tons of Skills 是一个模型无关的 agent 技能市场平台，提供 harness-free 的规范层（canonical layer）与生成式适配器，配套 ccpi npm 包管理器。平台收录 430 个目录插件、2,731 个可见技能，按 19 个类别组织，通过 tonsofskills.com 提供按类别、插件、技能、任务包与认证层级的浏览入口。仓库区分四类制品：规范技能、生成适配器、一方包、上游镜像，并记录来源出处与许可信息。Claude Code 是当前经验证的原生 harness，其他 harness 尚未完成原生路径验证。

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

- harness-free 规范层 + 经验证的适配器架构
- ccpi CLI 支持 pnpm 全局安装与技能包安装
- 430 插件 / 2,731 技能按 19 类组织，数字附复现命令
- 镜像默认托管，记录上游作者、许可与固定 commit

## 适用场景

- 为 Claude Code 查找并安装现成的 agent 技能插件
- 按 DevOps、安全、测试等类别浏览可复用技能包
- 将自己的插件提交到市场并通过上游镜像分发

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A model-agnostic agent-skills platform.** The canonical layer is harness-free by construction; Claude Code is curr
> L34: ccpi install devops-automation-pack

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/tons-of-skills-marketplace 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2919 --> 3000
    line [2925, 2926, 2932, 2935, 2941, 2945, 2948, 2952, 2953, 2957, 2959, 2964, 2965, 2971, 2974, 2976, 2980, 2989, 2990, 2989, 2991, 2992, 2994, 2994]
```

2026-11-18 2,925 → 2026-12-17 2,994（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `74feff375c9f` · [字段定义](../../DATASET.md)*
