# emperorclaw/emperorclaw

⭐ 476 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/emperorclaw/emperorclaw) · [官网](https://emperorclaw.com) · 组织维护 · 中文 README

**自托管 AI agent 团队控制台：任务、审批、预算与 MCP 服务**

自托管于 PostgreSQL 的 agent 编排控制平面：为多 agent 团队提供组织架构、任务看板、人工审批、按 agent 的月度预算与成本追踪、作用域化的公司知识库（Company Brain），并内置 MCP 服务器供外部 AI 客户端按权限读写。配合 Hermes、OpenClaw 运行时使用，每个 agent 运行在独立容器中。提供 Web 仪表盘、iPhone 与 Apple Watch 原生应用（无 Android），支持多公司隔离租户、团队/角色/公司模板。许可证为 FSL-1.1-Apache-2.0，两年后转为 Apache 2.0。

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

- 按 agent/客户/项目作用域的知识注入与服务器端访问隔离
- 内置 MCP 服务器（OAuth 2.1 + PKCE），外部客户端可查询公司数据
- 按 agent 的月度预算、成本追踪（CSV 导出）与人工审批门
- 五套团队模板与九个角色模板一键创建 agent 与知识

## 适用场景

- 在自有服务器上集中管理多 agent 团队的任务与审批
- 为不同客户隔离 agent 的工作内容与知识范围
- 按 agent 设定预算上限并追踪 token 成本
- 让 Claude Desktop 等外部 AI 客户端按权限查询公司信息

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L27: One agent is a tool. Five agents doing sales, support, research and content are a team, and a team needs an org cha
> L56: EmperorClaw runs a spec-compliant **MCP server at `/mcp`**. Claude Code, Codex, Claude Desktop and any other MCP cl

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `cf097197bae6` · [字段定义](../../DATASET.md)*
