# zereight/gitlab-mcp

⭐ 2,162 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护 · 中文 README

**给 AI 客户端提供 GitLab 操作工具的 MCP 服务器**

将 GitLab 的项目、合并请求、issue、流水线、wiki、发布等能力封装为 MCP 工具（默认 40 个，共 293 个），供 Claude Code、Cursor、VS Code 等 MCP 客户端调用；支持 stdio/SSE/Streamable HTTP 三种传输、PAT/OAuth 等四种认证、JMESPath 结果压缩与按需 discover_tools 激活工具集以控制 token 预算。另提供无需 MCP 注册的 Skill + CLI 使用路径。需要 Node.js >=20。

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

- 293 个工具覆盖 projects、MR、issues、pipelines、wiki 等 GitLab 资源
- 默认仅加载 40 个核心工具，通过 discover_tools 按会话按需激活
- 支持 stdio、SSE、Streamable HTTP 传输与 PAT/本地 OAuth/MCP OAuth/远程授权
- 提供独立于 MCP 的 Skill + CLI 使用路径

## 适用场景

- 让 Claude Code / Cursor 直接查询和管理 GitLab 上的 MR 与流水线日志
- 团队通过远程 HTTP 部署共享的 MCP 服务并按用户授权
- 在终端用 CLI 获取完整 diff 与 job 日志而不走 MCP

## 场景标签

 · 领域:开发者工具/DevOps 集成

## 证据(README 行号)

> L139: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags
> L141: Supports PAT, OAuth, read-only mode, dynamic API URLs, and remote authorization for VS Code, Claude, Cursor, Copil
> L22: > **Token budget:** MCP clients send the whole `tools/list` to the model at session start. Keep the default (~40 to

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2105 --> 2165
    line [2110, 2112, 2114, 2115, 2120, 2126, 2128, 2129, 2130, 2131, 2132, 2133, 2134, 2137, 2140, 2145, 2149, 2150, 2151, 2152, 2157, 2160]
```

2026-11-18 2,110 → 2026-12-17 2,160（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `cec3874a7ed0` · [字段定义](../../DATASET.md)*
