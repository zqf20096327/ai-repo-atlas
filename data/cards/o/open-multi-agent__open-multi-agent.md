# open-multi-agent/open-multi-agent

⭐ 7,095 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/open-multi-agent/open-multi-agent) · [官网](https://open-multi-agent.com/go/repo) · 组织维护 · 中文 README

**自托管 TypeScript 多智能体运行时，带审批门与可验证运行记录**

面向需要在自有环境中运行 Agent 的组织：以 npm 库形式提供 @open-multi-agent/core，支持 runAgent 单智能体、runTasks 流水线、runTeam 目标分解三种模式，内置人工审批门（可跨进程重启续跑）、运行日志 verifyRun 离线校验、治理角色检查与 egress 策略。无遥测、无托管控制面，追踪数据本地存储并可用离线 Run Viewer 回放。需 Node.js 22+；示例可无 API key 用脚本化模型响应驱动。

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

- durable approvals：重启后可从已审内容续跑
- verifyRun 离线校验运行日志一致性（不证明日志未被篡改）
- 内置多 Provider 适配器，本地服务经 baseURL 接入
- 离线 Run Viewer 回放任务 DAG 与 span 瀑布

## 适用场景

- 企业内部自托管运行多智能体工作流并保留审计记录
- 在执行计划或调用工具前插入人工审批环节
- 在本地模型/受限网络环境下运行 Agent 并控制外呼策略

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4:  OMA (Open Multi-Agent) is a self-hosted TypeScript agent runtime for coordinating agents, adding human approval gat
> L69: - **Your keys, your models.** Built-in adapters for Anthropic, OpenAI, Azure OpenAI, Bedrock, Gemini, Grok, NVIDIA,
> L101: `runTeam()` decomposes a goal into a task graph across agents. One model call turns the goal into task specs with 

## 星数曲线

```mermaid
xychart-beta
    title "open-multi-agent/open-multi-agent 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 7014 --> 7103
    line [7041, 7021, 7051, 7056, 7058, 7059, 7061, 7065, 7068, 7069, 7067, 7071, 7072, 7080, 7084, 7085, 7086, 7088, 7096, 7095, 7095]
```

2026-11-02 7,041 → 2026-12-05 7,095（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `d123e044357b` · [字段定义](../../DATASET.md)*
