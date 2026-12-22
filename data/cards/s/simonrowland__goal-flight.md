# simonrowland/goal-flight

⭐ 20 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/simonrowland/goal-flight) · 个人维护

**把 Claude Code 变成长时编码项目编排器的插件**

以 Claude Code / Grok Bot 会话为编排器，将软件项目目标分解为带 SCOPE/ACCEPTANCE 的闭式工作块，派发给 codex、grok、cursor、claude-cli 等编码 agent（本地或 SSH 远程节点）执行 plan/act/test/review 循环。每个提交前经执行者自审加独立评审门控；运行状态持久化在项目文件中，可在压缩、重启后恢复；提供 RAG 语料、限压路由与 doctor 健康检查。安装方式为 git clone 到 Claude Code skills 目录，主平台 macOS，Windows 需 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编排器收集需求、与用户确定架构后将工作块派发给多个编码 agent
- 每个提交块经 7 类对抗性自审加独立评审门控
- 持久化项目状态文件支持压缩/重启后恢复，多时长无人值守运行
- 可选构建 RAG 语料避免 worker 反复重读代码库

## 适用场景

- 让多个编码 agent 按架构文档分块协作完成一个软件项目
- 夜间无人值守运行并保留可恢复的项目状态
- 在多个厂商的编码 agent 间分摊用量与速率限制

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: goal-flight turns a Claude Code session into the **orchestrator** of a long-running
> L12: attention, settles the architecture with you before code is written, then dispatches the
> L13: work to a range of coding agents: codex, grok, cursor, claude, running locally or on

## 星数曲线

```mermaid
xychart-beta
    title "simonrowland/goal-flight 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-23 20 → 2026-12-22 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a5597cb139c5` · [字段定义](../../DATASET.md)*
