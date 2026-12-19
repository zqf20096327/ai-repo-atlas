# zereight/gitlab-mcp

⭐ 2,160 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护 · 中文 README

**面向 AI 客户端操作 GitLab 的 MCP 服务器（294 个工具）**

一个连接 GitLab 的 MCP 服务器，通过 REST/GraphQL API 提供项目、合并请求、issue、流水线、wiki、发布等 294 个工具。默认仅加载 40 个核心工具以控制 token 开销，可用 discover_tools 按会话激活其他类别；提供 stdio、SSE、Streamable HTTP 三种传输方式，支持 PAT、本地 OAuth2、MCP OAuth 代理与远程授权四种认证。另提供不依赖 MCP 的 Skill + CLI 路径，以及 jmespath 结果过滤与压缩输出选项。需 Node.js >=20。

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

- 294 个工具覆盖项目、MR、issue、流水线、wiki、发布、标签、里程碑
- 默认 40 工具 + discover_tools 按需激活以控制 token 预算
- stdio/SSE/Streamable HTTP 三种传输，四种认证方式
- 等价的 Skill + CLI 路径，可在终端直接调用

## 适用场景

- 让 Claude Code/Cursor 等 AI 客户端查看与操作 GitLab 合并请求
- 在对话中读取失败的流水线作业日志
- 团队通过远程 HTTP 部署共享的 MCP 接入点
- 不注册 MCP 时用 CLI 在终端执行 GitLab 工作流

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L141: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags
> L20: **Default: 40 tools** (38 `core` + `discover_tools` + `help`). 294 tools exist in total (291 in toolsets + `execute
> L163: |**Node.js**|>=20.0.0|Often >=24|Node.js 20+ for stdio via `mcp-remote`|

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2110 --> 2166
    line [2114, 2115, 2120, 2126, 2128, 2129, 2130, 2131, 2132, 2133, 2134, 2137, 2140, 2145, 2149, 2150, 2151, 2152, 2157, 2160, 2162, 2160]
```

2026-11-20 2,114 → 2026-12-19 2,160（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `db24e467adbd` · [字段定义](../../DATASET.md)*
