# jmagly/aiwg

⭐ 240 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jmagly/aiwg) · [官网](https://aiwg.io) · 个人维护

**为已有 AI 编码工具提供可复用项目上下文与专家工作流**

AIWG 将 agents、skills、rules、templates 等资源部署到用户已有的 AI 工具（如 Claude、Codex、Copilot、Cursor）可读取的路径，保持单一事实来源。核心机制是 `aiwg use` 把 Markdown/YAML 文件复制到各 provider 的项目或用户级路径，支持 19 个命名 provider 集成加一个 generic 适配器。附带持久化工件记忆（.aiwg/）、后台编排、成本遥测、健康诊断等可选工具，以及可选的 Jev 决策卸载。通过 npm 全局安装 CLI，提供引导式 setup 访谈（检查-审查-应用三步），并可另行安装带 Docker/KVM 沙箱执行器的 AIWG Cockpit。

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

- 单一事实来源部署到 19 个命名 provider 集成，另有 generic 适配器
- 项目/用户/全局三种部署 scope，支持多项目共享
- 持久化工件记忆（.aiwg/）使决策跨会话延续
- 可选 Agentic Sandbox 执行器（Docker 或 KVM/libvirt）支持隔离运行

## 适用场景

- 给 Claude Code/Copilot/Cursor 等工具安装统一的团队工作流与规则
- 跨会话维护需求、评审报告等软件工程工件
- 多个仓库共享同一套 agent 指令与专家角色配置

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L6: **Reusable project context and specialist workflows for the AI tools you already use.**
> L164: AIWG gives your AI assistant reusable project context and specialist workflows. Its deployment layer connects thos
> L166: one source of truth works across 19 named provider integrations. A twentieth `generic` adapter emits portable file

## 星数曲线

```mermaid
xychart-beta
    title "jmagly/aiwg 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-28", "2027-01-01"]
    y-axis "stars" 232 --> 241
    line [233, 234, 235, 237, 238, 239, 240, 240]
```

2026-12-03 233 → 2027-01-01 240（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3c25fca745b2` · [字段定义](../../DATASET.md)*
