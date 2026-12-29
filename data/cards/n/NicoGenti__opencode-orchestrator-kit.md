# NicoGenti/opencode-orchestrator-kit

⭐ 13 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/NicoGenti/opencode-orchestrator-kit) · [官网](https://nicogenti.github.io/opencode-orchestrator-kit/) · 个人维护

**面向 OpenCode CLI 的多 Agent 任务编排插件套件**

以 OpenCode 2 插件（npm 包）形式安装的编排套件：由一个只做路由、不写代码的 orchestrator agent 将请求委派给 explorer/planner/developer-fixer/test-engineer/security 等专职 agent，每步使用 9 段式任务规范。模型按五个 tier（ROUTER/REASONING/CODE/FAST/REVIEW）映射，便宜或本地模型承担探索类任务。计划以看板文件形式存放在仓库 plan/ 目录中，配合 .context 会话分片记忆，支持跨会话续作。面向长周期、多阶段的编码工作，单文件小任务被明确排除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 路由层与专职 agent 分离：orchestrator 只分类与委派，不编辑应用代码
- 五级模型 tier 映射，按任务成本选择模型，用户需自配 provider 映射
- 计划看板（draft/in-progress/qa/complete）与 .context 会话分片记忆存于 Git 仓库
- 以 OpenCode 2 插件运行时注册 16 个 agent、5 个命令、11 个 skill

## 适用场景

- 跨多天、多阶段的大型改动需要可续作的计划看板
- 想让不同强度的模型按任务成本分工协作
- 涉及认证/加密等改动需要独立安全审查环节

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A cost-aware, multi-agent workflow for OpenCode: one router agent that never writes code, and specialists that eac
> L25: On **OpenCode 2** the kit is the `opencode-orchestrator-kit` plugin, published on npm: agents, commands and skills 
> L63: ## Install on OpenCode 2 (plugin — recommended)

## 星数曲线

```mermaid
xychart-beta
    title "NicoGenti/opencode-orchestrator-kit 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-15", "2026-12-20", "2026-12-29"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-04 10 → 2026-12-29 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `82ae65bc93b3` · [字段定义](../../DATASET.md)*
