# verygoodplugins/mcp-automem

⭐ 68 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/verygoodplugins/mcp-automem) · [官网](https://automem.ai/) · 组织维护

**给 MCP 客户端接入 AutoMem 图+向量持久记忆的服务端**

本仓库是连接 AI 平台与 AutoMem 记忆后端的 MCP 客户端/集成层：提供 npx 引导安装器（写 .env、配置各客户端、带 .bak 备份与 dry-run）、Claude Desktop 的 .mcpb 扩展、Claude Code 插件与 hooks、Cursor 规则文件等平台集成。记忆本身由独立的 AutoMem 服务提供（FalkorDB + Qdrant 的图+向量存储），需先本地 git clone/make dev 或 Railway/Docker 部署，支持 11 种记忆关系类型、store/recall 等工具与远程 HTTP MCP 桥接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npx 引导安装器：选择部署位置、验证连接、写 .env 并配置多个 agent（支持 --dry-run）
- 记忆后端为 FalkorDB + Qdrant 的图+向量存储，支持 11 种可声明的记忆关系类型
- 提供 Claude Desktop .mcpb 一键扩展、Claude Code 插件、Cursor 本地插件等多平台集成
- 可选 sidecar 将 AutoMem 暴露为 HTTPS 远程 MCP 端点（Streamable HTTP/SSE/OAuth）

## 适用场景

- 让 Claude Code / Codex 等编码助手跨会话记住项目决策与代码风格
- 多设备间同步同一份 AI 记忆
- 为不支持本地进程的客户端（如网页版 Claude）提供远程记忆接入

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L30: AutoMem MCP connects your AI to persistent memory powered by **AutoMem** - a graph-vector memory service.
> L199: **This repo (mcp-automem):**
> L201: - MCP client that connects AI platforms to AutoMem

## 星数曲线

```mermaid
xychart-beta
    title "verygoodplugins/mcp-automem 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2027-01-02"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-12-04 67 → 2027-01-02 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `25c8e9760ef7` · [字段定义](../../DATASET.md)*
