# jtalk22/slack-mcp-server

⭐ 34 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jtalk22/slack-mcp-server) · [官网](https://mcp.revasserlabs.com) · 个人维护

**给 AI 编码客户端接入 Slack 的本地 MCP 服务器：25 个工具读未读/线程/搜索**

以 MCP 服务器形式运行的 Slack 接入层：通过本地 Slack Desktop 或 Chrome 已登录会话（或自带 xoxp- 作用域应用）连接工作区，向 Cursor、Claude Code、VS Code、Codex CLI、Gemini CLI 等 MCP 客户端提供 25 个工具（15 只读、7 写入、3 工作流），覆盖未读扫描、线程展开、工作区搜索、文件与 Canvas 读取、引用式追更简报。支持 stdio、Docker、Streamable HTTP 三种运行方式；提供 --read-only/--draft-writes 写入控制、来源信任标记与 --tools 工具档位以削减 schema token。要求 Node.js 20+。另有付费托管云服务提供定时晨报与 365 天记忆。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25 个 MCP 工具：未读、线程、搜索、文件、Canvas、追更简报
- 复用本地 Slack Desktop/Chrome 会话，无需应用审批队列，Slack Free 可用
- --read-only 卸载全部 7 个写工具，消息带 self/internal/external/bot 信任标记
- stdio/Docker/Streamable HTTP 三种运行方式，支持 --tools 档位降低 token 开销

## 适用场景

- 让 Cursor/Claude Code 里的 agent 汇总我的未读与 @提及
- 在工作区历史消息中检索某次决策的讨论线程
- 值班交接时让 agent 总结未解决 issue

## 场景标签

 · 领域:开发者工具/MCP 服务器

## 证据(README 行号)

> L7:  25 local MCP tools for unreads, threads, workspace search, canvases, files, and replies.
> L28: |**Every MCP client & runtime**|Works over `stdio`, Docker (`ghcr.io`), or stateless Streamable HTTP in **Cursor**,
> L51: Requires **Node.js 20+** (Node 22/24 recommended). Follow your workspace’s acceptable-use policy; on Enterprise Gri

## 星数曲线

```mermaid
xychart-beta
    title "jtalk22/slack-mcp-server 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-19 33 → 2027-01-02 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b6e5aa521a4f` · [字段定义](../../DATASET.md)*
