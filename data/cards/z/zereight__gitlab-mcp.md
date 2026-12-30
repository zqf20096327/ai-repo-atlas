# zereight/gitlab-mcp

⭐ 2,173 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护

**让 AI 客户端通过 MCP 管理 GitLab 的服务器**

GitLab 的 MCP 服务器：默认加载 38 个 core 工具（共 294 个），覆盖项目、合并请求、issue、流水线、wiki、release、tag、milestone 等操作，通过 GitLab REST/GraphQL API 访问。支持 PAT、本地 OAuth2、MCP OAuth 代理、远程授权四种认证方式，支持 stdio/SSE/Streamable HTTP 三种传输；提供工具按需激活（discover_tools）控制 token 预算，并提供 jmespath 过滤与压缩结果。npm/Homebrew 安装，要求 Node.js >=20，另有免 MCP 的 Skill + CLI 使用路径。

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

- 294 个工具覆盖 GitLab 项目/MR/issue/流水线/wiki 等，默认仅加载 40 个以控制 token
- 四种认证方式：PAT、本地 OAuth2、MCP OAuth 代理、远程授权
- stdio/SSE/Streamable HTTP 三种传输模式，支持自托管 GitLab
- 内置 Agent Skill 与 CLI，可不注册 MCP 直接使用

## 适用场景

- 在 Cursor/Claude Code 里用自然语言查看 MR diff 和流水线日志
- 团队托管共享的 MCP 服务器，多用户各自带 token 访问 GitLab
- 让 AI agent 自动化 GitLab 的日常项目管理操作

## 场景标签

 · 领域:开发工具/MCP 服务器

## 证据(README 行号)

> L3: # GitLab MCP Server
> L21: **Default: 40 tools** (38 `core` + `discover_tools` + `help`). 294 tools exist in total (291 in toolsets + `execute
> L142: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `92d55a6b6000` · [字段定义](../../DATASET.md)*
