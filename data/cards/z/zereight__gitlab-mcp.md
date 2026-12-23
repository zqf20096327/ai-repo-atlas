# zereight/gitlab-mcp

⭐ 2,165 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护

**GitLab 的 MCP 服务器：让 LLM 客户端通过 294 个工具操作 GitLab**

以 MCP 协议向 Claude Code、Cursor、Codex 等 AI 客户端暴露 GitLab 操作能力的服务器，覆盖项目、合并请求、issue、流水线、wiki、发布、标签、里程碑等，通过 GitLab REST/GraphQL API 实现。默认仅加载 40 个核心工具以控制 token 预算，可用 discover_tools 按会话激活更多类别。支持 stdio/SSE/Streamable HTTP 三种传输、PAT/OAuth/远程授权四种认证，另提供不依赖 MCP 的 Skill + CLI 路径。MIT 许可，要求 Node.js >=20。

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

- 294 个工具，默认加载 40 个核心工具，discover_tools 按需激活
- stdio/SSE/Streamable HTTP 三种传输方式与四种认证方法
- jmespath 结果过滤与 compact 模式压缩超大响应
- 不依赖 MCP 的 Skill + CLI 等价路径，支持全量输出

## 适用场景

- 在 Claude Code/Cursor 中让 AI 查看合并请求 diff 与流水线日志
- 团队自建 HTTP MCP 服务并按用户令牌做远程授权
- 用 CLI 让 agent 执行 GitLab 运维且绕过 schema 开销

## 场景标签

 · 领域:开发者工具/LLM 工具接入

## 证据(README 行号)

> L142: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags
> L144: Supports PAT, OAuth, read-only mode, dynamic API URLs, and remote authorization for VS Code, Claude, Cursor, Copil
> L153: - **Client-friendly setup** — examples for Claude Code, Codex, Antigravity, OpenCode, Copilot, Cline, Roo Code, Cu

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2110 --> 2170
    line [2115, 2120, 2126, 2128, 2129, 2130, 2131, 2132, 2133, 2134, 2137, 2140, 2145, 2149, 2150, 2151, 2152, 2157, 2160, 2162, 2160, 2163, 2165]
```

2026-11-24 2,115 → 2026-12-23 2,165（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f608afc5c107` · [字段定义](../../DATASET.md)*
