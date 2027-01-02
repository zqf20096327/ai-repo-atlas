# open-multi-agent/open-multi-agent

⭐ 7,213 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/open-multi-agent/open-multi-agent) · [官网](https://open-multi-agent.com/go/repo) · 组织维护 · 中文 README

**自托管 TypeScript 多智能体运行时：审批门、可验证运行记录**

OMA 是一个以 npm 库形式提供的 TypeScript agent 运行时，提供 runAgent/runTasks/runTeam 三种执行模式，围绕多智能体协调、人工审批门、可离线校验的运行日志（journal/verifyRun）与治理结论检查构建。无遥测、无托管控制面，密钥与模型由使用方自管；任务调度覆盖顺序、重试与依赖，支持检查点恢复与 OpenTelemetry 可选适配。需要 Node.js 22+，面向需要在自有环境中运行并审计 agent 的组织与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- durable approvals：重启后可从已审批内容继续的持久化审批门
- verifiable journal：记录模型输入、工具调用与结果，verifyRun() 离线一致性校验
- runTeam() 将目标分解为任务图，确定性调度器执行，协调器不在运行中被咨询
- 离线 Run Viewer 回放运行：任务 DAG、span 瀑布与逐任务证据

## 适用场景

- 企业内部自托管多智能体工作流并保留可审计运行记录
- 在关键步骤（派发任务/调用工具）前加入人工审批
- 在本地或国内模型上运行 agent 并执行出站策略控制
- 将 PR 审查、安全分析等场景搭建为可编排的 agent 团队

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L4:  OMA (Open Multi-Agent) is a self-hosted TypeScript agent runtime for coordinating agents, adding human approval gat
> L71: - **Your keys, your models.** Built-in adapters for Anthropic, OpenAI, Azure OpenAI, Bedrock, Gemini, Grok, NVIDIA,

## 星数曲线

```mermaid
xychart-beta
    title "open-multi-agent/open-multi-agent 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7083 --> 7221
    line [7095, 7094, 7095, 7096, 7102, 7105, 7107, 7109, 7110, 7111, 7110, 7112, 7117, 7118, 7121, 7171, 7188, 7192, 7195, 7199, 7201, 7204, 7208, 7209, 7210, 7210]
```

2026-12-04 7,095 → 2027-01-02 7,210（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `16193507c792` · [字段定义](../../DATASET.md)*
