# zereight/gitlab-mcp

⭐ 2,167 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护 · 中文 README

**给 AI 客户端接入 GitLab 的 MCP 服务器，提供 294 个操作工具**

通过 GitLab REST/GraphQL API 管理项目、合并请求、issue、流水线、wiki、release、tag、milestone 等资源的 MCP 服务器，供 Claude Code、Cursor、Copilot 等 MCP 客户端调用。默认仅加载 40 个核心工具以控制 schema token 开销，通过 discover_tools 按会话激活其余工具集；支持 stdio、SSE、Streamable HTTP 三种传输，PAT/本地 OAuth2/MCP OAuth/远程授权四种认证方式，并内置 Skill + CLI 的无 MCP 使用路径。需 Node.js ≥20。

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

- 294 个工具覆盖项目/MR/issue/流水线/wiki 等资源，默认仅加载 40 个以控制 token 预算
- 支持 stdio、SSE、Streamable HTTP 传输与 PAT、OAuth2、MCP OAuth、远程授权四种认证
- 提供 jmespath 结果过滤与压缩回复选项以缩减 MCP 响应体积
- 内置 Agent Skill 与 CLI，可不经 MCP 注册直接在终端使用

## 适用场景

- 让 AI 助手直接读取 MR 变更文件与流水线作业日志
- 在 IDE 中用自然语言管理 GitLab 项目与 issue
- 为团队部署共享的 HTTP MCP 服务，多用户各自持 token 接入

## 场景标签

 · 领域:开发者工具/LLM工具集成

## 证据(README 行号)

> L142: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags
> L144: Supports PAT, OAuth, read-only mode, dynamic API URLs, and remote authorization for VS Code, Claude, Cursor, Copil
> L152: - **Multiple transports** — stdio for local clients, SSE for legacy clients, and Streamable HTTP for modern remote

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2122 --> 2171
    line [2126, 2128, 2129, 2130, 2131, 2132, 2133, 2134, 2137, 2140, 2145, 2149, 2150, 2151, 2152, 2157, 2160, 2162, 2160, 2163, 2165, 2167, 2167]
```

2026-11-26 2,126 → 2026-12-25 2,167（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e91822d8d6f3` · [字段定义](../../DATASET.md)*
