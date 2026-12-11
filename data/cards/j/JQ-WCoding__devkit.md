# JQ-WCoding/devkit

⭐ 4 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/JQ-WCoding/devkit) · 个人维护

**团队开发工作流 Claude Code 插件：分析到 PR/MR 全流程**

以 Claude Code 插件形式提供的团队开发工具包，将同一套开发工作流（分析→实现→验证→提交→推送→PR/MR）部署到任意仓库，不预置项目规则、不依赖任务跟踪器。包含会话与守护钩子、14 个斜杠命令（分析、实现、屏幕开发、检查、运行应用、提交、推送、PR 发布、并行任务、清理、同行评审、规则骨架初始化、技能建议等）和多个子代理，通过人审节点、可执行前提校验、file:line 证据与 JSON 运行记录支撑流程。技能与文档为英文，Claude 按请求语言回答。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖分析→实现→验证→提交→推送→PR/MR 的分阶段斜杠命令
- 会话钩子注入判断原则，guard 钩子在 shell 命令执行前强制 Git 与服务器启动规则
- 并行任务拆分至子代理并在独立 git worktree 中执行
- 通用风险清单与 file:line 证据校验（verifier 代理输出 VERDICT 判定）

## 适用场景

- 在任意仓库统一团队的 Claude Code 开发工作流
- 让 AI 按批准的计划实现功能并附带回滚 SQL
- 对共享分支上的队友提交做同行评审

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: A Claude Code team dev kit that sets up the same development workflow in any repository and any business domain. It 
> L26: |Setup|`/devkit:setup`|Lays down the shared rules skeleton `docs/rules/` (common, Git, environments, an empty gloss

## 星数曲线

```mermaid
xychart-beta
    title "JQ-WCoding/devkit 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-10 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `769d365b6ec3` · [字段定义](../../DATASET.md)*
