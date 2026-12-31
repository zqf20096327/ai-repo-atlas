# zereight/gitlab-mcp

⭐ 2,176 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护 · 中文 README

**面向 AI 客户端的 GitLab MCP 服务器：294 个工具操作 MR/issue/流水线**

通过 GitLab REST/GraphQL API 提供 294 个 MCP 工具，覆盖项目、合并请求、issue、流水线、wiki、发布、标签、里程碑等操作。默认仅加载 40 个核心工具以控制 tools/list 的 token 开销，可按类别通过 discover_tools 激活。支持 stdio、SSE、Streamable HTTP 三种传输，四种认证方式（PAT、本地 OAuth2、MCP OAuth 代理、远程授权），并内置 Skill + CLI 等效路径供不注册 MCP 的场景使用。MIT 许可，需 Node.js >=20。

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

- 294 个工具覆盖项目/MR/issue/流水线/wiki 等操作
- 默认 40 工具 + discover_tools 按需激活以控制 token 预算
- stdio/SSE/Streamable HTTP 三种传输与四种认证方式
- Skill + CLI 等效路径，无需 MCP 注册

## 适用场景

- 在 Claude Code / Cursor 里用自然语言查看与审查 GitLab 合并请求
- 让 agent 读取失败的流水线任务日志并分页获取输出
- 团队通过远程 HTTP 部署共享 MCP 服务器并按用户授权
- 自托管 GitLab 实例接入自定义 API URL 与代理设置

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: # GitLab MCP Server
> L143: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags
> L145: Supports PAT, OAuth, read-only mode, dynamic API URLs, and remote authorization for VS Code, Claude, Cursor, Copil

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2128 --> 2180
    line [2132, 2133, 2134, 2137, 2140, 2145, 2149, 2150, 2151, 2152, 2157, 2160, 2162, 2160, 2163, 2165, 2167, 2169, 2168, 2169, 2173, 2176]
```

2026-12-02 2,132 → 2026-12-31 2,176（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `ad5359b94386` · [字段定义](../../DATASET.md)*
