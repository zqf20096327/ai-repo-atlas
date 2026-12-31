# 0ldh/claude-code-agents-orchestra

⭐ 86 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/0ldh/claude-code-agents-orchestra) · 个人维护

**把 Claude Code 扩展为 40 个专职子代理协作的开发团队插件**

一个 Claude Code 插件：提供近 40 个单一职责的子代理（代码审查、安全审计、数据库优化、各框架开发、数据/AI 工程、量化/Web3 等），每个代理是一个独立提示词，在自己的上下文窗口中执行并汇报。提供三种使用方式：由 Claude 自动委派、按名称或 @ 提及调用，以及先出计划、等待用户批准再并行执行的编排工作流。代理按 Opus/Sonnet 标注模型，可通过 settings.json 统一模型或禁用不需要的代理；也可将代理文件手动复制到 .claude/agents 独立使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 近 40 个专职子代理，覆盖架构、开发、QA、数据/AI、金融/Web3 等类别
- 编排工作流：先分类任务、生成计划并等待用户批准，无依赖步骤并行执行
- 支持 settings.json 强制统一子代理模型（CLAUDE_CODE_SUBAGENT_MODEL）或按名单禁用代理
- 代理文件可脱离插件手动复制到 ~/.claude/agents 独立使用

## 适用场景

- 让 Claude Code 按专职分工审查、调试、重构项目代码
- 复杂任务先看执行计划、批准后由多代理并行完成
- 为 unfamiliar 代码库生成结构与依赖的风险报告
- 禁用不需要的代理以节省上下文 token

## 场景标签

`编码 Agent` `代码审查` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: > Nearly 40 specialist subagents for Claude Code, and an optional workflow that puts them to work together. See the 
> L7: Each specialist is a prompt with one focused job, such as reviewing code, tuning a database or building with Laravel

## 星数曲线

```mermaid
xychart-beta
    title "0ldh/claude-code-agents-orchestra 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-18", "2026-12-31"]
    y-axis "stars" 85 --> 88
    line [86, 87, 86, 86]
```

2026-12-02 86 → 2026-12-31 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3b206606fc4f` · [字段定义](../../DATASET.md)*
