# zereight/gitlab-mcp

⭐ 2,160 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护 · 中文 README

**面向 AI 客户端的 GitLab MCP 服务器：让 LLM 操作 GitLab**

一个通过 MCP 协议向 LLM 客户端暴露 GitLab REST/GraphQL API 能力的服务器，总计 294 个工具，覆盖项目、合并请求、issue、流水线、wiki、release、tag、milestone 等。默认仅加载 40 个核心工具以控制 token 预算，可通过 discover_tools 按会话激活更多类别。支持 PAT、本地 OAuth2、MCP OAuth 代理、远程授权四种认证方式，stdio/SSE/Streamable HTTP 三种传输，支持自托管 GitLab 与动态 API URL。另提供等价的 Skill + CLI 路径，无需 MCP 注册即可在终端使用。要求 Node.js >=20。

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

- 294 个工具覆盖 GitLab 项目/MR/issue/流水线/wiki 等
- 默认 40 工具的 token 预算控制与 discover_tools 按需激活
- PAT/本地 OAuth2/MCP OAuth/远程授权四种认证方式
- 等价的 Skill + CLI 路径，无需 MCP 注册

## 适用场景

- 在 Claude Code 或 Cursor 中让 AI 查看与审查合并请求差异
- 让 agent 通过工具读取失败的流水线作业日志
- 团队通过远程 HTTP 部署共享的 GitLab MCP 服务
- 在终端用 CLI 直接获取完整 diff 与日志负载

## 场景标签

 · 领域:开发者工具/LLM 工具接入

## 证据(README 行号)

> L141: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags
> L143: Supports PAT, OAuth, read-only mode, dynamic API URLs, and remote authorization for VS Code, Claude, Cursor, Copil

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 22 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 2111 --> 2166
    line [2115, 2120, 2126, 2128, 2129, 2130, 2131, 2132, 2133, 2134, 2137, 2140, 2145, 2149, 2150, 2151, 2152, 2157, 2160, 2162, 2160, 2160]
```

2026-11-22 2,115 → 2026-12-21 2,160（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `e93b17fd0d90` · [字段定义](../../DATASET.md)*
