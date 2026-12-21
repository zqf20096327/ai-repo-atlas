# worklyn-ai/worklyn

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/worklyn-ai/worklyn) · [官网](https://www.worklyn.team) · 组织维护

**自托管的多编码代理编排平台：计划、构建、审查由人审批**

自托管开源平台（TypeScript/Apache-2.0），将 Claude Code、Codex、Gemini CLI 组成受监督的 AI 软件团队：管理代理制定计划，专家代理（后端、前端、QA、安全或自定义）并行工作，AI 审查者与安全检查逐行审查，每次变更需人工批准（应用内或 Telegram 一键审批），批准后以用户 git 账号提交 pull request。支持 npx/npm/Docker/源码安装，多机 worker 架构，任务在休眠与重启后可恢复。运行需 Node 22.16+、git 及已登录的编码 AI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多代理流水线：计划→并行构建→AI 审查→安全检查→人工审批
- 混合使用 Claude Code、Codex、Gemini CLI，各机使用本机账号登录
- 每台 PC/服务器可作 worker，任务跨休眠与重启存活
- 提供 MCP 端点，可从自有 AI 工具查询项目、派发任务

## 适用场景

- 团队让多个编码代理并行完成开发任务并逐行审查
- 在 Telegram 或应用内审批代理的每一步变更
- 多台自有机器组成 worker 池执行代理工作

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Your AI software team: Claude Code, Codex and Gemini CLI plan, build and test. You approve every step.
> L23: Give a goal, and an AI manager plans it. Specialist agents build it across your own machines, an AI reviewer and a 
> L29: - **A team, not a chat.** A manager plans, specialists (backend, frontend, QA, security, or ones you describe) work

## 星数曲线

```mermaid
xychart-beta
    title "worklyn-ai/worklyn 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-12 12 → 2026-12-21 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3b501353ff8c` · [字段定义](../../DATASET.md)*
