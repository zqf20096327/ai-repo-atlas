# zereight/gitlab-mcp

⭐ 2,168 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护 · 中文 README

**面向 AI 客户端的 GitLab MCP 服务器，覆盖 294 个工具**

通过 GitLab REST/GraphQL API 暴露项目、合并请求、issue、流水线、wiki、发布、里程碑等操作的 MCP 服务器。默认仅加载约 40 个核心工具以控制 token 预算，可按会话调用 discover_tools 激活类别，总计 294 个工具。支持 PAT、本地 OAuth2、MCP OAuth 代理与远程授权四种认证方式，传输层覆盖 stdio、SSE 与 Streamable HTTP；另提供 Skill + CLI 等价路径，不注册 MCP 也可在终端执行相同工作流。MIT 许可，需 Node.js 20 以上。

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

- 默认 40 工具、按需 discover_tools 激活，总计 294 个工具
- PAT / 本地 OAuth2 / MCP OAuth / 远程授权四种认证方式
- stdio、SSE、Streamable HTTP 三种传输方式
- Skill + CLI 等价路径，可脱离 MCP 在终端使用

## 适用场景

- 让 Claude Code、Cursor 等 MCP 客户端直接读取 MR diff 与流水线日志
- 团队通过自托管 HTTP 端点共享 GitLab 操作能力
- 用 jmespath 过滤与紧凑结果控制上下文 token 消耗

## 场景标签

 · 领域:开发者工具/LLM 工具接入

## 证据(README 行号)

> L21: **Default: 40 tools** (38 `core` + `discover_tools` + `help`). 294 tools exist in total (291 in toolsets + `execute
> L142: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags
> L153: - **Client-friendly setup** — examples for Claude Code, Codex, Antigravity, OpenCode, Copilot, Cline, Roo Code, Cu

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2125 --> 2173
    line [2129, 2130, 2131, 2132, 2133, 2134, 2137, 2140, 2145, 2149, 2150, 2151, 2152, 2157, 2160, 2162, 2160, 2163, 2165, 2167, 2169, 2168]
```

2026-11-28 2,129 → 2026-12-27 2,168（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `410448cdecd8` · [字段定义](../../DATASET.md)*
