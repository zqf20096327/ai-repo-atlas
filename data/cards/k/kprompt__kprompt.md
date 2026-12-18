# kprompt/kprompt

⭐ 59 · Go · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/kprompt/kprompt) · [官网](https://kprompt.ai) · 组织维护

**给 AI Agent 与 Kubernetes 集群之间加安全闸门的 MCP 服务器与 CLI**

kprompt 是一个运行于 Kubernetes 环境的开源 CLI/MCP 服务器：面向使用 Claude Code、Codex、Cursor 等 coding agent 操作集群的开发者/运维者。Agent 经 MCP 获得只读与根因分析工具（investigate/why/timeline/impact），变更请求被编译为带 actions/diff/risk/blast radius 的 PlanResult JSON，默认只出计划不执行，需人工以 TTY y/N 或 --approve 应用；wipe 类意图直接拒绝。自然语言推理用用户自备的 LLM（本地 Ollama 或云厂商 BYOK key），kubeconfig 凭据不上传。README 标注为实验性软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 面向 Agent 的只读 MCP 服务器：读/查因/规划工具，线上无 apply 工具与 --approve
- 自然语言 → 类型化 PlanResult（actions、diff、risk、blast radius），变更需人工审批
- 硬拒绝 wipe 类意图；13 个 LLM provider，含本地 Ollama 与任意 OpenAI 兼容端点
- 集成 Helm、Prometheus、OpenTelemetry、Grafana、Argo、GitHub GitOps

## 适用场景

- 让 coding agent 排查集群故障但不允许其直接变更资源
- 在终端用自然语言生成 scale/rollback 等 K8s 变更计划并人工审批后应用
- CI 中用 --output json 的 PlanResult 做 jq 门禁和 GitOps PR
- 本地 kind 集群零成本跑通 observe→plan→approve→apply 流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: kprompt gives your agent a **Kubernetes MCP server that cannot mutate**. The agent gets rich read and root-cause to
> L160: General-purpose agents are getting very good at operating infrastructure. What they lack is a contract: a typed pl
> L314: The core contract is **Prompt → Intent → Plan → Safety → Approval → Executor → Kubernetes**.

## 星数曲线

```mermaid
xychart-beta
    title "kprompt/kprompt 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 43 --> 60
    line [44, 46, 50, 51, 52, 53, 55, 59, 59]
```

2026-11-19 44 → 2026-12-18 59（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5c957ebd5c1c` · [字段定义](../../DATASET.md)*
