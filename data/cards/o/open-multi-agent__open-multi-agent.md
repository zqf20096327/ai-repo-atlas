# open-multi-agent/open-multi-agent

⭐ 7,209 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/open-multi-agent/open-multi-agent) · [官网](https://open-multi-agent.com/go/repo) · 组织维护 · 中文 README

**自托管 TypeScript 多智能体运行时：审批门禁与可审计运行记录**

OMA 是一个自托管的 TypeScript 智能体运行时库，用于协调多个智能体、插入人工审批门禁、离线检查运行记录。提供三种执行模式：runAgent() 单智能体、runTasks() 显式流水线、runTeam() 由目标自动规划任务图。通过持久化存储实现重启后从已审批内容继续；运行日志记录模型输入、工具调用与结果，verifyRun() 离线校验一致性。无遥测、无托管控制面，支持本地模型与外部 egress 策略。需要 Node.js 22+。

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

- 持久化人工审批门禁，重启后可从已审批内容恢复
- 运行日志记录模型输入/工具调用/结果，verifyRun() 离线校验
- egress 策略（offline/allowlist），连接前强制检查
- runTeam() 一次模型调用分解目标为任务图，确定性调度器执行

## 适用场景

- 企业内部自托管智能体工作流并保留审计记录
- 高风险工具调用前加入人工审批环节
- 本地/离线环境运行多智能体协作任务

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4:  OMA (Open Multi-Agent) is a self-hosted TypeScript agent runtime for coordinating agents, adding human approval gat
> L52: `runAgent()` runs a single agent, `runTasks()` executes an explicit pipeline, and `runTeam()` plans from a goal. Th

## 星数曲线

```mermaid
xychart-beta
    title "open-multi-agent/open-multi-agent 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 7076 --> 7221
    line [7088, 7096, 7095, 7094, 7095, 7096, 7102, 7105, 7107, 7109, 7110, 7111, 7110, 7112, 7117, 7118, 7121, 7171, 7188, 7192, 7195, 7199, 7201, 7204, 7208, 7209]
```

2026-12-02 7,088 → 2026-12-31 7,209（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `e1987b48d50f` · [字段定义](../../DATASET.md)*
