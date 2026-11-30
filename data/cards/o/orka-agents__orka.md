# orka-agents/orka

⭐ 52 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/orka-agents/orka) · [官网](https://orka-agents.github.io/orka/) · 组织维护

**在 Kubernetes 集群上编排运行 AI 代理与编码代理的平台**

Orka 是面向 Kubernetes 的多代理编排平台：用户以 YAML Task 描述工作，平台在 Pod 中运行，通过 REST API、CLI 或内置 dashboard 读取结果。支持三类任务——调用 Anthropic/OpenAI/Azure OpenAI 等模型端点（含网页搜索、代码执行工具）、运行 Codex/Claude Code/Copilot CLI/OpenCode 等编码代理操作 git 仓库并开 PR、运行任意容器命令。模型密钥保留在集群 Secrets 内，人员与 CI 使用作用域 token。安装依赖 kubectl 与 Helm，官方声明处于实验阶段、API 可能变更、不建议生产使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- YAML Task 在 Pod 中运行，经 REST API/CLI/dashboard 读取结果
- 三类任务：模型调用、编码代理开 PR、任意容器命令
- 模型密钥留在集群，平台按 namespace 治理可用模型与提供商
- 支持 Teams、Telegram、A2A 网关与定时任务调度

## 适用场景

- 为每个 PR 自动排队并回帖审查意见
- 给 issue 打标签让代理规划实现并开 PR
- 每晚定时跑依赖审计与安全扫描
- 为团队现有编码代理集中托管密钥

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Run AI agents on your Kubernetes cluster. The keys stay in the cluster.**
> L13: Orka lets you hand a piece of work to an AI agent and get the result back, with
> L28: Model keys never leave the cluster. People and CI get a token; the platform team decides

## 星数曲线

```mermaid
xychart-beta
    title "orka-agents/orka 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-30"]
    y-axis "stars" 33 --> 53
    line [36, 38, 34, 46, 47, 49, 50, 51, 52, 52]
```

2026-10-28 36 → 2026-11-30 52（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9a79b3a7f459` · [字段定义](../../DATASET.md)*
