# zereight/gitlab-mcp

⭐ 2,137 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护 · 中文 README

**给 AI 客户端接入 GitLab 的 MCP 服务器（291 个工具）**

基于 GitLab REST/GraphQL API 的 MCP 服务器，提供项目、合并请求、issue、流水线、wiki、发布等 291 个工具。默认仅加载 40 个核心工具以控制 token 开销，通过 discover_tools 按会话激活更多分类。支持 stdio、SSE 与 Streamable HTTP 三种传输，PAT/本地 OAuth2/MCP OAuth/远程授权四种认证，内置 CLI 路径可不注册 MCP 直接使用，提供 jmespath 结果过滤与压缩输出。MIT 许可，需 Node.js >=20。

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

- 291 个工具覆盖 GitLab 项目/MR/issue/流水线/wiki 等操作
- 默认 40 个核心工具控制 token 预算，discover_tools 按需激活
- stdio/SSE/Streamable HTTP 三种传输与四种认证方式
- 等价的 Skill + CLI 路径，无需 MCP 注册即可在终端执行

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端直接操作 GitLab 合并请求与流水线
- 团队部署共享的远程 GitLab MCP 服务（多用户各自携带 token）
- 在终端用 CLI 查看完整 diff 与 job 日志，配合 AI 工作流使用

## 场景标签

 · 领域:开发者工具/AI 工具集成

## 证据(README 行号)

> L139: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags
> L141: Supports PAT, OAuth, read-only mode, dynamic API URLs, and remote authorization for VS Code, Claude, Cursor, Copil
> L145: - **Default 40 tools (38 `core` + `discover_tools` + `help`); 291 total** — start lean; call `discover_tools` to a

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 2056 --> 2144
    line [2063, 2091, 2097, 2100, 2102, 2104, 2105, 2106, 2110, 2112, 2114, 2115, 2120, 2126, 2128, 2129, 2130, 2131, 2132, 2133, 2134, 2137, 2137]
```

2026-11-07 2,063 → 2026-12-07 2,137（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `c27d3f99fb37` · [字段定义](../../DATASET.md)*
