# verygoodplugins/mcp-automem

⭐ 68 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/verygoodplugins/mcp-automem) · [官网](https://automem.ai/) · 组织维护

**给 MCP 客户端接入 AutoMem 持久记忆服务的连接器**

本仓库是 AutoMem（图+向量记忆服务）的 MCP 客户端：通过 npx 引导安装器配置 Claude Desktop、Cursor、Claude Code、OpenAI Codex 等平台连接 AutoMem 后端，提供 store/recall/associate/update/delete 等记忆工具，支持混合检索（向量、关键词、标签、图扩展）、11 种关系类型、多跳推理召回，并附带 Cursor 规则、Claude Code hooks 等平台集成。AutoMem 后端需另行运行（本地 Docker、Railway 或已有端点）；Windows hooks 依赖 POSIX shell。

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

- npx 引导安装器写入配置并保留 .bak 备份，支持 --dry-run/--yes
- 混合检索：向量、关键词、标签、时序与图扩展，含诊断参数
- 11 种可编写的关系类型与批量关联（≤500）
- 提供 .mcpb 扩展、Claude Code 插件与 Railway 部署的远程 MCP sidecar

## 适用场景

- 让 Claude/Cursor 等工具跨会话记住编码偏好与决策
- 多平台共享同一份持久记忆库
- 为无法运行本地进程的客户端部署 HTTPS MCP 端点

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L30: AutoMem MCP connects your AI to persistent memory powered by **AutoMem** - a graph-vector memory service.
> L195: - MCP client that connects AI platforms to AutoMem

## 星数曲线

```mermaid
xychart-beta
    title "verygoodplugins/mcp-automem 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-27"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-28 67 → 2026-12-27 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `56321fe23fe6` · [字段定义](../../DATASET.md)*
