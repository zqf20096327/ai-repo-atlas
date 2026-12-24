# emperorclaw/emperorclaw

⭐ 476 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/emperorclaw/emperorclaw) · [官网](https://emperorclaw.com) · 组织维护 · 中文 README

**自托管 AI agent 团队控制平面：任务、审批、预算与 MCP**

面向运行 AI agent 团队的企业，提供自托管（PostgreSQL + Docker）控制平面：组织架构图、任务看板、人工审批门、按 agent 月度预算与成本追踪、作用域化的公司知识（Company Brain），并内置符合规范的 MCP 服务器（OAuth 2.1 + PKCE），供 Claude Code、Codex 等 MCP 客户端查询。附带 iPhone 与 Apple Watch 应用，无 Android 版。许可证为 FSL-1.1-Apache-2.0，两年后转为 Apache 2.0。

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

- 内置 MCP 服务器（/mcp），外部 AI 可按作用域查询公司数据
- 按 agent 预算与多维成本追踪（运行/模型/项目/客户），CSV 导出
- 服务器端强制的成员与客户隔离（access scope）
- 五个团队模板与九个角色模板一键创建 agent 与聊天

## 适用场景

- 在自有服务器上管理多个 AI agent 组成的工作团队
- 按客户隔离 agent 工作内容并限制成员可见范围
- 为每个 agent 设置月度预算与审批策略控制支出

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The control center for companies that run on AI agents.
> L27: One agent is a tool. Five agents doing sales, support, research and content are a team, and a team needs an org cha
> L56: EmperorClaw runs a spec-compliant **MCP server at `/mcp`**. Claude Code, Codex, Claude Desktop and any other MCP cl

## 星数曲线

```mermaid
xychart-beta
    title "emperorclaw/emperorclaw 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 482 --> 558
    line [552, 488, 489, 489]
```

2026-12-19 552 → 2026-12-24 489（-63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `f998e699e176` · [字段定义](../../DATASET.md)*
