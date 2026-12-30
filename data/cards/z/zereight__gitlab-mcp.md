# zereight/gitlab-mcp

⭐ 2,173 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护

**为 AI 客户端提供 GitLab 操作工具的 MCP 服务器**

通过 GitLab REST/GraphQL API 暴露 294 个工具的 MCP 服务器，覆盖项目、合并请求、issue、流水线、wiki、发布、标签、里程碑等操作。默认仅加载约 40 个工具以控制上下文 token 占用，可通过 discover_tools 按会话激活更多类别；提供 stdio/SSE/Streamable HTTP 三种传输，支持 PAT、本地 OAuth2、MCP OAuth 代理与远程授权四种认证方式，并内置 Skill + CLI 的无 MCP 使用路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认 40 个核心工具、按需 discover_tools 激活，控制 tools/list token 预算
- 支持 stdio、SSE、Streamable HTTP 三种传输方式
- PAT、本地 OAuth2、MCP OAuth、远程授权四种认证路径
- 内置 Agent Skill 与 CLI，可不注册 MCP 直接使用

## 适用场景

- 让 Claude Code、Cursor 等客户端直接查看与操作 GitLab 合并请求和流水线日志
- 团队通过自托管 GitLab 实例配置远程 HTTP MCP 服务
- 在终端用 CLI 获取完整 diff 和任务日志输出

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L142: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags
> L144: Supports PAT, OAuth, read-only mode, dynamic API URLs, and remote authorization for VS Code, Claude, Cursor, Copil

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2127 --> 2177
    line [2131, 2132, 2133, 2134, 2137, 2140, 2145, 2149, 2150, 2151, 2152, 2157, 2160, 2162, 2160, 2163, 2165, 2167, 2169, 2168, 2169, 2173]
```

2026-12-01 2,131 → 2026-12-30 2,173（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b1ac69d13cfc` · [字段定义](../../DATASET.md)*
