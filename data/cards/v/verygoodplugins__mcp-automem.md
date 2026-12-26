# verygoodplugins/mcp-automem

⭐ 68 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/verygoodplugins/mcp-automem) · [官网](https://automem.ai/) · 组织维护

**给 Claude/Cursor 等 MCP 工具接入持久图+向量记忆**

该仓库是 AutoMem 记忆服务的 MCP 客户端与配置工具集：通过 store/recall/associate/update/delete 等记忆操作，把 AI 会话中的决策、偏好与上下文写入由 FalkorDB（图）+ Qdrant（向量）构成的 AutoMem 后端，支持混合排序检索、多跳扩展与批量写入。提供 npx 引导安装器、Claude Desktop .mcpb 扩展、Claude Code 插件、Cursor 规则与 hook 等平台集成，并可经 Railway/Docker sidecar 暴露远程 HTTP MCP 端点。需先运行 AutoMem 服务方可使用。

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

- 图+向量混合检索，支持多跳推理与标签/时间/分数过滤
- 11 种可编写的记忆关系类型，支持批量关联（≤500）
- npx 引导安装器生成各平台配置，写前预览与 .bak 备份
- 可选 HTTP sidecar 为无法运行本地进程的客户端提供远程 MCP

## 适用场景

- 让 Claude Code/Cursor 跨会话记住我的编码风格与项目决策
- 在多个设备和 MCP 平台间共享同一份记忆
- 为不能跑本地进程的 Web 端客户端部署远程记忆端点

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L191: - MCP client that connects AI platforms to AutoMem
> L198: - Deployment guides (local, Railway, Docker, production)

## 星数曲线

```mermaid
xychart-beta
    title "verygoodplugins/mcp-automem 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-26"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-27 67 → 2026-12-26 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9a41b95fe3a8` · [字段定义](../../DATASET.md)*
