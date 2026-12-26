# zereight/gitlab-mcp

⭐ 2,169 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护

**面向 MCP 客户端的 GitLab MCP 服务器，提供 294 个工具管理 GitLab 资源**

通过 GitLab REST/GraphQL API 暴露 294 个工具（默认仅加载 40 个以控制 token 预算，其余经 discover_tools 按会话激活）的项目、MR、issue、pipeline、wiki 管理服务器，供 Claude Code、Cursor 等支持 MCP 的客户端调用。支持 PAT、本地 OAuth、MCP OAuth 代理与远程授权四种认证，stdio/SSE/Streamable HTTP 三种传输；另有不依赖 MCP 的 CLI 路径。需要 Node.js >=20。内置 GitLab 官方 MCP 服务器的对比说明。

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

- 294 个工具，默认 core 工具集 40 个，discover_tools 按需激活
- PAT、本地 OAuth2、MCP OAuth、远程授权四种认证方式
- stdio、SSE、Streamable HTTP 三种传输，支持自托管 GitLab
- jmespath 结果过滤与 compact 输出以缩减 MCP 回复体积

## 适用场景

- 让 Claude Code / Cursor 等 MCP 客户端直接查看与操作 GitLab MR、issue、pipeline
- 读取失败的 pipeline job 日志而无需在 GitLab UI 中翻找
- 多用户部署中每个调用者用各自 token 访问共享 MCP 服务

## 场景标签

 · 领域:开发者工具/LLM 工具集成

## 证据(README 行号)

> L3: # GitLab MCP Server
> L21: **Default: 40 tools** (38 `core` + `discover_tools` + `help`). 294 tools exist in total (291 in toolsets + `execute
> L142: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2124 --> 2173
    line [2128, 2129, 2130, 2131, 2132, 2133, 2134, 2137, 2140, 2145, 2149, 2150, 2151, 2152, 2157, 2160, 2162, 2160, 2163, 2165, 2167, 2169]
```

2026-11-27 2,128 → 2026-12-26 2,169（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `14df3ca68ddf` · [字段定义](../../DATASET.md)*
