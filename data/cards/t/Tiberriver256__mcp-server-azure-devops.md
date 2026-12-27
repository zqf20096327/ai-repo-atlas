# Tiberriver256/mcp-server-azure-devops

⭐ 409 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Tiberriver256/mcp-server-azure-devops) · 组织维护

**把 AI 助手接入 Azure DevOps 的 MCP 服务器**

通过 stdio 或 Streamable HTTP 将 Claude Desktop、Cursor、VS Code 等 AI 客户端连接到 Azure DevOps Server（本地部署版）与 Azure DevOps Services，暴露 105 个工具、13 个工具集、workflow prompts、参数补全、`ado://` 资源与 MCP 事件。支持 Server 2019/2020/2022，提供 pat、azure-identity、azure-cli、entra-obo 四种认证方式，带交互式初始化向导、doctor 配置校验、`--toolsets`/`--read-only` 工具范围控制。要求 Node.js >=24.0.0。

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

- 105 个工具分属 13 个工具集，工具声明 object-rooted outputSchema 与 structuredContent
- 支持本地部署 Azure DevOps Server 2019/2020/2022 及 /tfs 与非 /tfs 集合 URL
- 四种认证方式：pat、azure-identity、azure-cli、entra-obo
- 交互式 init 向导生成 ado-mcp.env，并提供 doctor 校验命令

## 适用场景

- 让 Claude Desktop/Cursor 等客户端直接操作 Azure DevOps 的 PR、Boards、CI
- 本地部署 Azure DevOps Server 的团队接入 AI 助手
- 通过 --read-only 限定 AI 工具权限进行只读操作

## 场景标签

 · 领域:开发者工具/DevOps

## 证据(README 行号)

> L9: Connect AI assistants to Azure DevOps Server (on-premises) and Azure DevOps Services over stdio or Streamable HTTP. 
> L11: > **Official server versus community server:** Microsoft maintains the official cloud-focused server at microsoft/a
> L21: The wizard detects your Git remote, checks your Server or Cloud connection live, and writes a self-documenting `ado

## 星数曲线

```mermaid
xychart-beta
    title "Tiberriver256/mcp-server-azure-devops 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-18", "2026-12-27"]
    y-axis "stars" 403 --> 410
    line [404, 405, 406, 407, 406, 407, 409, 409]
```

2026-11-28 404 → 2026-12-27 409（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `fcb2d6506668` · [字段定义](../../DATASET.md)*
