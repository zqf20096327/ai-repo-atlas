# jtalk22/slack-mcp-server

⭐ 33 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/jtalk22/slack-mcp-server) · [官网](https://mcp.revasserlabs.com) · 个人维护

**把 Slack 会话暴露为 25 个 MCP 工具的本地服务器**

一个本地运行的 MCP 服务器，将已登录的 Slack Desktop/Chrome 会话或受限 OAuth 应用的凭据封装为 25 个工具（15 读、7 写、3 工作流），覆盖未读扫描、线程展开、工作区搜索、文件/Canvas 读取与受限写入。通过 stdio、Docker（ghcr.io）或无状态 Streamable HTTP 接入 MCP 客户端。安全机制包括 --read-only 模式注销全部写工具、每条消息打信任层级标签（self/internal/external/bot）、严格来源模式下外发写入被暂存，以及按档位裁剪工具以降低 schema token 占用。需 Node.js 20+。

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

- 25 个工具覆盖未读、线程、搜索、文件、Canvas 与受限写入
- --read-only 注销全部 7 个写工具，消息携带信任层级戳
- --tools essentials/read 档位减少 72%/45% 的 schema token
- npm 发布与 ghcr.io 容器带 Sigstore 签名溯源

## 适用场景

- 让 agent 汇总昨天的未读和 @mentions 并按需回复/知悉分组
- 搜索工作区历史消息找到某决策的讨论线程
- 汇总值班频道最近未解决的问题做交接简报

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L7:  25 local MCP tools for unreads, threads, workspace search, canvases, files, and replies.
> L27: |**Every MCP client & runtime**|Works over `stdio`, Docker (`ghcr.io`), or stateless Streamable HTTP in **Cursor**,

## 星数曲线

```mermaid
xychart-beta
    title "jtalk22/slack-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-19 33 → 2026-12-23 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3acf59e9a5e1` · [字段定义](../../DATASET.md)*
