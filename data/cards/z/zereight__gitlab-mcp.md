# zereight/gitlab-mcp

⭐ 2,167 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护 · 中文 README

**给 AI 客户端接入 GitLab 的 MCP 服务器：294 个工具管理项目/MR/流水线**

一个面向 MCP 客户端的 GitLab 服务器，通过 GitLab REST/GraphQL API 提供项目管理、合并请求、issue、流水线、wiki、发布等 294 个工具。默认只加载 40 个核心工具以控制上下文 token 开销，可按会话用 discover_tools 按类别激活。支持 PAT、本地 OAuth2、MCP OAuth 代理、远程授权四种认证方式，stdio/SSE/Streamable HTTP 三种传输；另提供不依赖 MCP 的 Skill + CLI 路径。需 Node.js >= 20，npm/Homebrew/npx/Docker 均可安装。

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

- 294 个工具覆盖项目、MR、issue、流水线、wiki、release 等
- 默认 40 工具按需激活，控制 tools/list 的 token 预算（约 11k）
- 支持 PAT、OAuth2、MCP OAuth、远程授权四种认证与 stdio/SSE/HTTP 传输
- 提供不依赖 MCP 的 Skill + CLI 等价路径与 JMESPath 结果过滤

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端直接查询和管理 GitLab 仓库
- 在对话中分步审阅合并请求的变更文件与 diff
- 通过 AI 助手查看失败的流水线作业日志
- 团队托管部署 MCP 服务器并按用户分发 GitLab 令牌

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L21: **Default: 40 tools** (38 `core` + `discover_tools` + `help`). 294 tools exist in total (291 in toolsets + `execute
> L142: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags
> L144: Supports PAT, OAuth, read-only mode, dynamic API URLs, and remote authorization for VS Code, Claude, Cursor, Copil

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2116 --> 2171
    line [2120, 2126, 2128, 2129, 2130, 2131, 2132, 2133, 2134, 2137, 2140, 2145, 2149, 2150, 2151, 2152, 2157, 2160, 2162, 2160, 2163, 2165, 2167]
```

2026-11-25 2,120 → 2026-12-24 2,167（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9011fb1ae857` · [字段定义](../../DATASET.md)*
