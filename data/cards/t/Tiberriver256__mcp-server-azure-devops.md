# Tiberriver256/mcp-server-azure-devops

⭐ 409 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Tiberriver256/mcp-server-azure-devops) · 组织维护

**连接 AI 助手与 Azure DevOps 的 MCP 服务器**

将 AI 助手接入 Azure DevOps Server（本地部署）与 Azure DevOps Services 的 MCP 服务器，通过 stdio 或 Streamable HTTP 暴露 106 个工具（13 个工具集）、工作流提示、参数补全、`ado://` 资源与 MCP 事件。支持本地部署版 Server 2019/2020/2022，提供 pat/azure-identity/azure-cli/entra-obo 四种认证方式与 --read-only 只读范围限制。需 Node.js ≥24，通过 npx 交互式向导完成配置，可写入 Claude Desktop、Cursor、VS Code、Claude Code 或 Docker 配置。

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

- 106 个工具、13 个工具集，支持 --toolsets 范围裁剪与 fail-closed --read-only
- 四种认证方式：pat、azure-identity、azure-cli、entra-obo（无状态多用户 HTTP）
- npx 交互式向导自动检测 Git remote 并生成 ado-mcp.env 配置文件
- Streamable HTTP 模式带 Host/Origin 检查、速率限制与 webhook

## 适用场景

- 让 Claude Desktop/Cursor/VS Code 等 AI 客户端操作 Azure DevOps 的 PR、看板与 CI
- 本地部署 Azure DevOps Server 的团队接入 AI 助手
- 以只读模式将 Azure DevOps 数据安全暴露给 AI 助手
- 自托管 HTTP 部署并支持多用户认证

## 场景标签

 · 领域:开发者工具/DevOps 集成

## 证据(README 行号)

> L9: Connect AI assistants to Azure DevOps Server (on-premises) and Azure DevOps Services over stdio or Streamable HTTP. 
> L11: > **Official server versus community server:** Microsoft maintains the official cloud-focused server at microsoft/a

## 星数曲线

```mermaid
xychart-beta
    title "Tiberriver256/mcp-server-azure-devops 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-18", "2027-01-02"]
    y-axis "stars" 405 --> 410
    line [406, 407, 406, 407, 409, 409]
```

2026-12-04 406 → 2027-01-02 409（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `09697749e848` · [字段定义](../../DATASET.md)*
