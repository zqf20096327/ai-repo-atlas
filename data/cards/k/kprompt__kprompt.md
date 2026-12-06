# kprompt/kprompt

⭐ 51 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/kprompt/kprompt) · [官网](https://kprompt.ai) · 组织维护

**给 AI agent 与 Kubernetes 集群之间加安全闸门的 MCP 服务器与 CLI**

kprompt 以 MCP 服务器与 CLI 两种形态运行：agent 通过 MCP 获得只读的读取、根因分析（investigate/why/timeline/impact）与变更规划工具，所有变更被编译为带 actions、diff、risk、blast radius 的 PlanResult JSON，须由人在终端以 y/N 或 --approve 显式应用；wipe 类意图被硬拒绝。自然语言推理由用户自配的 LLM 完成（本地 Ollama 或云厂商 BYOK），默认 plan-only，README 标注为实验性软件并建议先在非生产集群使用。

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

- MCP 服务器只暴露读取与规划工具，无 apply 工具、线路上无 --approve
- 变更编译为带 diff、风险与爆炸半径的 PlanResult，默认 plan-only 待人工审批
- 支持 13 家 LLM 提供方，含本地 Ollama 与任意 OpenAI 兼容端点（BYOK）
- 内置 investigate/why/timeline/impact 根因分析与可选的 in-cluster 观察代理

## 适用场景

- 让 Claude Code/Codex/Cursor 以只读方式排查集群问题并生成待审批变更计划
- 运维在终端用自然语言执行 scale/rollback 等操作并逐条审批
- CI 中用 --output json 生成 PlanResult 供 jq 门禁与 GitOps PR 使用

## 场景标签

 · 领域:云原生/DevOps 基础设施

## 证据(README 行号)

> L3: **The safety gate between AI agents and your Kubernetes cluster.**
> L20: kprompt gives your agent a **Kubernetes MCP server that cannot mutate**. The agent gets rich read and root-cause to
> L50: - 🚧 **Agent gate over MCP** — plug kprompt into Claude Code, Codex, Cursor, or any MCP client. Read and plan tools 

## 星数曲线

```mermaid
xychart-beta
    title "kprompt/kprompt 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-06"]
    y-axis "stars" 42 --> 52
    line [43, 44, 46, 50, 51, 51]
```

2026-11-06 43 → 2026-12-06 51（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8bfefafb2131` · [字段定义](../../DATASET.md)*
