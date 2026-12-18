# zereight/gitlab-mcp

⭐ 2,162 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/zereight/gitlab-mcp) · [官网](https://zereight.github.io/gitlab-mcp/) · 个人维护 · 中文 README

**面向 AI 客户端接入 GitLab 的 MCP 服务器（294 工具）**

以 MCP 服务器形式把 GitLab 项目、合并请求、issue、流水线、wiki、release、milestone 等操作暴露给 AI 客户端，共 294 个工具，默认仅加载 38 个 core 工具以控制 tools/list 的 token 开销，可通过 discover_tools 按会话激活更多类别。支持 stdio、SSE、Streamable HTTP 三种传输，PAT/本地 OAuth2/MCP OAuth/远程授权四种认证，提供 JMESPath 结果过滤、压缩回复、Skill+CLI 等价路径与只读模式。MIT 许可，需 Node.js >=20。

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

- 默认 40 工具、按需 discover_tools 激活以控制 token 预算
- 四种认证方式：PAT、本地 OAuth2、MCP OAuth、远程授权
- stdio/SSE/Streamable HTTP 三种传输与自托管 GitLab 支持
- 内置 Agent Skill 与无需 MCP 的 Skill + CLI 等价路径

## 适用场景

- 在 Claude Code/Cursor 等客户端里用自然语言管理 MR 与流水线
- 让 agent 批量读取 MR 变更文件并分步审查 diff
- 团队部署共享 HTTP MCP 服务，多用户各自携带 PAT

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: # GitLab MCP Server
> L139: **Agent-workflow-optimized GitLab MCP** — manage projects, merge requests, issues, pipelines, wiki, releases, tags
> L150: - **Client-friendly setup** — examples for Claude Code, Codex, Antigravity, OpenCode, Copilot, Cline, Roo Code, Cu

## 星数曲线

```mermaid
xychart-beta
    title "zereight/gitlab-mcp 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2107 --> 2167
    line [2112, 2114, 2115, 2120, 2126, 2128, 2129, 2130, 2131, 2132, 2133, 2134, 2137, 2140, 2145, 2149, 2150, 2151, 2152, 2157, 2160, 2162]
```

2026-11-19 2,112 → 2026-12-18 2,162（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `4005a34bf82f` · [字段定义](../../DATASET.md)*
