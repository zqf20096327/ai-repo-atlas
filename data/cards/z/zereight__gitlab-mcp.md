# zereight/gitlab-mcp

⭐ 2,145 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护 · 中文 README

**为 AI agent 提供 GitLab 操作工具的 MCP 服务器（291 个工具）**

基于 Node.js 的 GitLab MCP 服务器，通过 GitLab REST/GraphQL API 提供项目、合并请求、issue、流水线、wiki、发布等 291 个工具，供 Claude Code、Cursor、Copilot 等 MCP 客户端调用。默认仅启用约 40 个 core 工具以控制发送给模型的 schema token 开销，可通过 discover_tools 按需激活类别。支持 PAT、本地 OAuth2、MCP OAuth 代理与远程授权四种认证，提供 stdio、SSE、Streamable HTTP 三种传输，也可不用 MCP 直接以 CLI 方式运行。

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

- 291 个工具（默认 40 个 core 工具，按需激活），覆盖项目/MR/issue/流水线/wiki 等
- 四种认证方式：PAT、本地 OAuth2、MCP OAuth 代理、远程授权
- stdio/SSE/Streamable HTTP 三种传输与自托管 GitLab 支持
- JMESPath 结果过滤与 CLI 全量输出的双路径设计

## 适用场景

- 在 Claude Code 或 Cursor 中用自然语言审查合并请求的变更文件与 diff
- 通过 agent 查询和分页读取流水线作业日志
- 团队托管部署时让每个用户使用自己的 GitLab token 访问共享 MCP 服务

## 场景标签

`代码审查` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L139: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags
> L141: Supports PAT, OAuth, read-only mode, dynamic API URLs, and remote authorization for VS Code, Claude, Cursor, Copil
> L20: **Default: 40 tools** (38 `core` + `discover_tools` + `help`). 291 tools exist in total (288 in toolsets + `execute

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 21 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2098 --> 2149
    line [2102, 2104, 2105, 2106, 2110, 2112, 2114, 2115, 2120, 2126, 2128, 2129, 2130, 2131, 2132, 2133, 2134, 2137, 2140, 2145, 2145]
```

2026-11-12 2,102 → 2026-12-11 2,145（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `9130f5a3554c` · [字段定义](../../DATASET.md)*
