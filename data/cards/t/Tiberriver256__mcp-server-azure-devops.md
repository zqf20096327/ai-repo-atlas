# Tiberriver256/mcp-server-azure-devops

⭐ 409 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Tiberriver256/mcp-server-azure-devops) · 组织维护

**连接 AI 助手与 Azure DevOps 的 MCP 服务器**

通过 stdio 或 Streamable HTTP 将 AI 助手接入 Azure DevOps Server（本地部署）与 Azure DevOps Services，提供 105 个工具、13 个工具集、workflow prompts、`ado://` 资源与 MCP 事件。支持 2019/2020/2022 版本、四种认证方式（pat/azure-identity/azure-cli/entra-obo）、`--toolsets` 范围限定与 `--read-only` 作用域。经 npm 分发，附带交互式配置向导、doctor 验证命令与 Docker 部署文档。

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

- 105 个工具、13 个工具集，支持 `--toolsets` 与 `--read-only` 限定
- 四种认证方式，含 entra-obo 无状态多用户 HTTP
- 交互式向导自动检测 Git remote 并写入 ado-mcp.env
- 支持本地部署的 Azure DevOps Server 2019/2020/2022

## 适用场景

- 让 Claude Desktop、Cursor、VS Code 等客户端操作 Azure DevOps 工作项与 PR
- 本地部署的 Azure DevOps Server 需要 MCP 接入
- 以只读模式向 AI 助手开放 DevOps 数据

## 场景标签

 · 领域:开发者工具/DevOps

## 证据(README 行号)

> L9: Connect AI assistants to Azure DevOps Server (on-premises) and Azure DevOps Services over stdio or Streamable HTTP. 
> L21: The wizard detects your Git remote, checks your Server or Cloud connection live, and writes a self-documenting `ado

## 星数曲线

```mermaid
xychart-beta
    title "Tiberriver256/mcp-server-azure-devops 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-18", "2026-12-22"]
    y-axis "stars" 402 --> 410
    line [403, 404, 405, 406, 407, 406, 407, 409, 409]
```

2026-11-23 403 → 2026-12-22 409（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `5d8309a09067` · [字段定义](../../DATASET.md)*
