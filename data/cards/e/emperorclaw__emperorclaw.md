# emperorclaw/emperorclaw

⭐ 476 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/emperorclaw/emperorclaw) · [官网](https://emperorclaw.com) · 组织维护

**自托管的 AI agent 团队控制平面：任务、审批与预算管理**

部署在自有服务器（Docker + PostgreSQL）的控制平面，用于管理 Hermes/OpenClaw 等 agent 团队：提供组织架构图、任务看板、人工审批门、按 agent 的月度预算与成本追踪、按公司/客户/项目/单个 agent 限定范围的 Company Brain 知识库，并在 /mcp 暴露 MCP 服务器（OAuth 2.1 + PKCE 或 token），供 Claude Code、Codex 等外部 MCP 客户端读写受范围约束的公司数据。附 iPhone 与 Apple Watch 应用（iOS 17+），无 Android 版；许可为 FSL-1.1-Apache-2.0，两年后转 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管 Docker Compose 栈（含 PostgreSQL），支持多公司隔离租户
- 内置 MCP 服务器，外部客户端以 OAuth 2.1+PKCE 或 token 接入
- 按 agent 的预算告警/暂停与多维成本追踪（CSV 导出）
- 成员与知识按客户/项目/agent 范围隔离，由服务端强制执行

## 适用场景

- 让多个 agent 分工协作并可视化组织架构与任务看板
- 为不同客户隔离可见的 agent 工作内容与知识
- 控制 agent 团队开销并在关键动作上人工审批
- 通过手机审批 agent 的请求和通知

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L27: One agent is a tool. Five agents doing sales, support, research and content are a team, and a team needs an org cha
> L56: EmperorClaw runs a spec-compliant **MCP server at `/mcp`**. Claude Code, Codex, Claude Desktop and any other MCP cl
> L99: |**Multiple AI providers**|Model and provider are set per agent; any model the runtime supports.|

## 星数曲线

```mermaid
xychart-beta
    title "emperorclaw/emperorclaw 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 469 --> 559
    line [552, 488, 489, 476, 476]
```

2026-12-19 552 → 2026-12-26 476（-76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `f075f5b654d5` · [字段定义](../../DATASET.md)*
