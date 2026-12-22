# emperorclaw/emperorclaw

⭐ 488 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/emperorclaw/emperorclaw) · [官网](https://emperorclaw.com) · 组织维护 · 中文 README

**给 AI agent 团队提供自托管控制面：任务、审批、预算与 MCP**

面向运行多个 AI agent 的团队的自托管控制面：以 PostgreSQL + Docker Compose 部署，提供 agent 组织架构、任务看板、人工审批门、按 agent 的月度预算与成本追踪、按公司/客户/项目/agent 四级作用域的知识库（Company Brain），并在 /mcp 内置 MCP 服务器供外部 AI 工具读写。配套原生 iPhone 与 Apple Watch 应用（iOS 17+），无 Android 应用。许可证为 FSL-1.1-Apache-2.0，两年后转为 Apache 2.0。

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

- 内置 MCP 服务器（/mcp），支持 OAuth 2.1 + PKCE 或作用域令牌接入
- 知识笔记按公司/客户/项目/单 agent 作用域过滤，服务端强制读取隔离
- 按 agent 的月度预算（80% 告警、到限暂停）与多维度成本追踪、CSV 导出
- 提供 5 个团队模板、9 个角色模板与 3 个公司模板的一步式初始化

## 适用场景

- 在一台 VPS 或家用服务器上管理多个 agent 的任务、审批与组织架构
- 给不同客户或承包商分配只能看到各自客户的 agent 与数据
- 按 agent 设定预算上限并追踪 token 花费
- 让 Claude Desktop/Codex 等外部 MCP 客户端查询公司知识与任务

## 场景标签

`多智能体` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L24: One agent is a tool. Five agents doing sales, support, research and content are a team, and a team needs an org cha
> L53: EmperorClaw runs a spec-compliant **MCP server at `/mcp`**. Claude Code, Codex, Claude Desktop and any other MCP cl
> L95: |**MCP**|Built-in server at `/mcp`: OAuth 2.1 + PKCE or a scoped token; reads and writes inside the scope.|

## 星数曲线

```mermaid
xychart-beta
    title "emperorclaw/emperorclaw 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-22"]
    y-axis "stars" 482 --> 558
    line [552, 488]
```

2026-12-19 552 → 2026-12-22 488（-64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `76bbe478defb` · [字段定义](../../DATASET.md)*
