# jmagly/aiwg

⭐ 232 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/jmagly/aiwg) · [官网](https://aiwg.io) · 个人维护

**为既有 AI 编码工具提供可复用项目上下文与专家工作流**

AIWG 是一个面向已有 AI 编码助手的部署层 CLI（npm 包）：把以 Markdown/YAML 编写的 agents、skills、rules、templates 等资产，按 19 个具名 provider 各自读取的路径复制部署，实现单一事实来源跨工具复用。内置项目工件持久化（.aiwg/）、后台编排、工件索引、成本遥测、健康诊断（aiwg doctor），以及 Jev 决策分流等可选能力；支持项目级、用户镜像与全局三种部署范围，可搭配自托管的 Agentic Sandbox 执行器。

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

- 单一事实来源部署到 19 个具名 provider 集成路径
- Agents/Skills/Commands/Rules/Behaviors/Templates 六类可编辑构建块
- 项目工件记忆 .aiwg/ 支持跨会话延续决策
- 三种部署范围：project/user 镜像/global bootstrap

## 适用场景

- 让 Claude Code 与 Cursor 共享同一套项目规范与工作流
- 在编码项目中运行安全审查、测试架构等多角色评审流程
- 将带边界约束的 LLM 决策分流以节省 token（Jev，需显式 opt-in）
- 为多仓库工作区建立可共享的用户级指令

## 场景标签

`多智能体` `提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: **Reusable project context and specialist workflows for the AI tools you already use.**
> L164: instructions to your provider: `aiwg use` copies markdown and YAML source files into the paths each provider reads
> L168: Around that core, AIWG ships agent-facing utilities for work that benefits from additional structure: persistent

## 星数曲线

```mermaid
xychart-beta
    title "jmagly/aiwg 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-28", "2026-11-29"]
    y-axis "stars" 224 --> 234
    line [225, 226, 227, 225, 229, 230, 232, 233, 232, 232]
```

2026-10-27 225 → 2026-11-29 232（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `76363900efce` · [字段定义](../../DATASET.md)*
