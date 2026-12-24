# kprompt/kprompt

⭐ 61 · Go · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/kprompt/kprompt) · [官网](https://kprompt.ai) · 组织维护

**面向 Kubernetes 运维者的 AI Agent 安全门：只读+计划，人工执行**

kprompt 是一个 Go 编写的 CLI 与 MCP server，位于 AI agent（Claude Code、Codex、Cursor 等）与 Kubernetes 集群之间。Agent 通过 MCP 获得只读与根因分析工具（investigate/why/timeline/impact），变更请求被编译为带 diff、风险与影响面的类型化 PlanResult，默认不执行；apply 是用户单独显式运行的步骤，wipe 类意图被硬性拒绝。自然语言计划在用户自有的 LLM 上运行（本地 Ollama 或 BYOK 云 key），凭 kubeconfig RBAC 生效。提供安装脚本、Homebrew、源码编译三种安装途径。README 标注为实验性软件。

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

- MCP server 只提供 read/plan 工具，无 apply 工具、线上无 --approve
- 变更编译为类型化 PlanResult（actions/diff/risk/blast radius），默认仅计划
- 内置 AI SRE 命令：investigate、why、timeline、impact
- 13 个 LLM provider，含本地 Ollama 与任意 OpenAI 兼容端点

## 适用场景

- 让 Claude Code/Cursor 等 agent 排查 K8s 故障但不直接改集群
- 终端里用自然语言生成变更计划后人工审批执行
- CI 中用 --output json 的 PlanResult 做 jq 门禁与 GitOps PR

## 场景标签

 · 领域:云原生/Kubernetes 运维基础设施

## 证据(README 行号)

> L20: kprompt gives your agent a **Kubernetes MCP server that cannot mutate**. The agent gets rich read and root-cause to
> L50: - 🚧 **Agent gate over MCP** — plug kprompt into Claude Code, Codex, Cursor, or any MCP client. Read and plan tools 
> L160: General-purpose agents are getting very good at operating infrastructure. What they lack is a contract: a typed pl

## 星数曲线

```mermaid
xychart-beta
    title "kprompt/kprompt 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 43 --> 62
    line [44, 46, 50, 51, 52, 53, 55, 59, 60, 61, 61]
```

2026-11-25 44 → 2026-12-24 61（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a840b5f67253` · [字段定义](../../DATASET.md)*
