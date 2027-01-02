# emperorclaw/emperorclaw

⭐ 474 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/emperorclaw/emperorclaw) · [官网](https://emperorclaw.com) · 组织维护 · 中文 README

**给 AI agent 团队的自托管管控平面：任务/审批/预算**

自托管于 PostgreSQL 的多 agent 控制平面，为运行 Hermes、OpenClaw 等运行时的 agent 团队提供组织架构、任务看板、人工审批、按 agent 的月度预算与成本追踪、范围化知识库（Company Brain）及内置 MCP 服务器，外部 AI 客户端可通过 OAuth 2.1 或令牌读写范围内的公司数据。提供 Web 面板与 iPhone/Apple Watch 原生应用，支持多公司隔离租户，内置团队/角色/公司模板。许可为 FSL-1.1-Apache-2.0，两年后转 Apache 2.0。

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

- 内置符合规范的 MCP 服务器（/mcp），支持 OAuth 2.1 + PKCE 或作用域令牌接入
- 按公司/客户/项目/agent 四级作用域的知识注入与读取过滤
- 按 agent 月度预算（80% 预警、到限暂停）与多维度成本追踪及 CSV 导出
- 团队/角色/公司模板一键创建 agent、群聊与 starter knowledge

## 适用场景

- 在一台服务器上统一管理多个 AI agent 的任务、审批与预算
- 给客户或外包人员仅开放其所属 agent 与客户数据的访问范围
- 让 Claude Code 等 MCP 客户端查询公司范围内的知识与任务

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L27: One agent is a tool. Five agents doing sales, support, research and content are a team, and a team needs an org cha
> L56: EmperorClaw runs a spec-compliant **MCP server at `/mcp`**. Claude Code, Codex, Claude Desktop and any other MCP cl
> L91: |**Agent budgets**|Monthly budget per agent: warning at 80%, paused at the limit, plus an automatic cost brake.|

## 星数曲线

```mermaid
xychart-beta
    title "emperorclaw/emperorclaw 星数(近 8 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 467 --> 559
    line [552, 488, 489, 476, 474, 475, 474, 474]
```

2026-12-19 552 → 2027-01-02 474（-78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `217384a04f73` · [字段定义](../../DATASET.md)*
