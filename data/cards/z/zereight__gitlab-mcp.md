# zereight/gitlab-mcp

⭐ 2,177 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护

**让 AI 客户端经 MCP 协议操作 GitLab 的服务器与 CLI**

面向 AI agent 工作流的 GitLab MCP 服务器及配套 CLI：默认加载 40 个工具，按需通过 discover_tools 激活至共 294 个工具，覆盖项目、合并请求、issue、流水线、wiki 等操作，经 GitLab REST/GraphQL API 交互。支持 PAT、本地 OAuth2 设备流、远程 MCP OAuth 代理等认证方式，stdio 与 Streamable HTTP 两种传输，可连接自托管 GitLab 实例。附带 Agent Skill + CLI 的非 MCP 等价工作流。要求 Node.js >=20，SSE 传输已声明将在 v4.0.0 移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认 40 个精简工具，discover_tools 按会话激活至 294 个
- 两步式 MR review：先列变更文件再批量取 diff
- PAT / OAuth2 设备流 / MCP OAuth 代理多种认证，stdio 与 Streamable HTTP 传输
- 内置 Agent Skill 与 CLI，提供非 MCP 工作流

## 适用场景

- 在 Claude Code / Cursor 中直接查看和操作 GitLab 合并请求与流水线日志
- 团队自托管共享的 GitLab MCP 服务器，多用户经 HTTP 接入
- 需要批量审查 MR 文件差异的开发工作流

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L5: **Agent-workflow-optimized Model Context Protocol server and CLI for GitLab.**
> L39: - **Lean by default, 294 tools when needed** — 40 default tools (`38 core` + `discover_tools` + `help`); expand on 
> L42: - **Flexible auth & transports** — PAT, local OAuth2 browser/device flow, MCP OAuth proxy (Claude.ai), and per-requ

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2130 --> 2181
    line [2134, 2137, 2140, 2145, 2149, 2150, 2151, 2152, 2157, 2160, 2162, 2160, 2163, 2165, 2167, 2169, 2168, 2169, 2173, 2176, 2177, 2177]
```

2026-12-04 2,134 → 2027-01-02 2,177（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1203168b5515` · [字段定义](../../DATASET.md)*
