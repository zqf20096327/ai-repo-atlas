# verygoodplugins/mcp-automem

⭐ 68 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/verygoodplugins/mcp-automem) · [官网](https://automem.ai/) · 组织维护

**给 MCP AI 工具接入 AutoMem 图+向量持久记忆的客户端**

本仓库是连接 AI 平台与 AutoMem 记忆服务的 MCP 客户端：提供 store/recall/associate/update/delete 等记忆操作，混合向量、关键词、标签与图扩展检索，支持跨会话与跨设备共享记忆。提供 npx 引导安装器、Claude Desktop .mcpb 扩展包与 Cursor/Claude Code/Copilot 等平台的规则和 hook 集成。需另行运行 AutoMem 后端（本地 Docker、Railway 或已有端点）；Windows 平台 hook 依赖 POSIX shell 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 客户端连接 AI 平台与 AutoMem 图+向量记忆后端（FalkorDB+Qdrant）
- 混合检索：向量、关键词、标签、时间与状态控制及图扩展，支持多跳推理参数
- npx 引导安装器写配置前展示 review plan 并保留 .bak 备份，支持 --dry-run
- 多平台集成：Claude Desktop .mcpb、Claude Code 插件、Cursor 规则与 hook

## 适用场景

- 让 Claude/Cursor 等工具跨会话记住编码风格与项目决策
- 多设备间同步同一份 AI 记忆
- 批量导入与按标签清理历史记忆条目

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L30: AutoMem MCP connects your AI to persistent memory powered by **AutoMem** - a graph-vector memory service.
> L191: - MCP client that connects AI platforms to AutoMem
> L197: - Backend memory service with graph + vector storage

## 星数曲线

```mermaid
xychart-beta
    title "verygoodplugins/mcp-automem 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-19", "2026-12-05", "2026-12-11"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68, 68]
```

2026-11-12 66 → 2026-12-11 68（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3674748b3a28` · [字段定义](../../DATASET.md)*
