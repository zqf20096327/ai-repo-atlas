# liveblocks/liveblocks-mcp-server

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/liveblocks/liveblocks-mcp-server) · [官网](https://liveblocks.io/docs/tools/mcp-server) · 组织维护

**让 AI 通过 MCP 管理 Liveblocks 房间、评论与通知的服务器**

Liveblocks 官方的 MCP server，使 AI 客户端能够调用 Liveblocks REST API 的部分功能：创建、修改、删除房间、threads、评论、通知等资源，并对 Storage 与 Yjs 具有只读访问。提供两种接入方式：托管服务器（连接 mcp.liveblocks.io，无需安装）与本地服务器（通过 npx 运行 GitHub 仓库）。README 给出 Cursor、Claude Code、Claude Desktop、Codex 四种客户端的配置步骤，均需在 dashboard 项目中获取 secret key 并以 bearer token 或环境变量传入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 暴露 Liveblocks REST API：管理房间、threads、评论、通知
- 对 Storage 与 Yjs 具有只读访问能力
- 提供托管服务器（免安装）与 npx 本地运行两种接入方式
- 支持 Cursor、Claude Code、Claude Desktop、Codex 四种客户端配置

## 适用场景

- 让 AI 助手代为创建和管理 Liveblocks 房间与通知
- 在 IDE（Cursor）中通过 MCP 操作协作应用的后台数据
- 用 Claude Code 管理项目中的评论与 threads

## 场景标签

 · 领域:开发者工具/AI 工具链

## 证据(README 行号)

> L10: This MCP server allows AI to use a number of functions from our REST API. For example, it can create, modify, and d
> L16: - **Hosted server** – connect to `https://mcp.liveblocks.io/mcp`. Nothing to install.
> L17: - **Local server** – run on your machine with `npx`.

## 星数曲线

```mermaid
xychart-beta
    title "liveblocks/liveblocks-mcp-server 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-21 20 → 2026-12-20 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e320c5e2594c` · [字段定义](../../DATASET.md)*
