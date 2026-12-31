# verygoodplugins/mcp-automem

⭐ 68 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/verygoodplugins/mcp-automem) · [官网](https://automem.ai/) · 组织维护

**MCP 客户端：为 Claude/Cursor 等 AI 工具接入 AutoMem 持久记忆**

本仓库是连接 AI 平台与 AutoMem 图-向量记忆服务的 MCP 客户端，提供配置向导、平台集成（Cursor 规则、Claude Code 钩子）与 .mcpb 扩展包。记忆操作含 store_memory（单条/批量≤500）、recall_memory（ID/标签枚举/混合排序检索）、associate_memories（11 种关系类型）、update/delete 与健康检查。需单独运行 AutoMem 后端（FalkorDB+Qdrant），可选本地 Docker、Railway 云部署或远程 HTTP sidecar。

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

- store/recall/associate/update/delete 六类记忆操作，批量支持 ≤500 条
- 混合排序检索：向量、关键词、标签、时间与图扩展多路组合
- 覆盖 Claude Desktop、Cursor、Claude Code、Codex 等多平台安装配置
- 可选远程 MCP sidecar（Streamable HTTP/OAuth）服务无法运行本地进程的客户端

## 适用场景

- 让编码助手跨会话记住项目决策与编码偏好
- 多设备间同步同一份 AI 记忆库
- 为网页版/移动端客户端部署远程 MCP 记忆端点

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L198: - MCP client that connects AI platforms to AutoMem
> L30: AutoMem MCP connects your AI to persistent memory powered by **AutoMem** - a graph-vector memory service.
> L206: - API server with FalkorDB + Qdrant

## 星数曲线

```mermaid
xychart-beta
    title "verygoodplugins/mcp-automem 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-31"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-12-02 67 → 2026-12-31 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f06ec9d7a306` · [字段定义](../../DATASET.md)*
