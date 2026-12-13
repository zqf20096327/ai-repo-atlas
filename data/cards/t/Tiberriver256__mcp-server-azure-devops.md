# Tiberriver256/mcp-server-azure-devops

⭐ 407 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Tiberriver256/mcp-server-azure-devops) · 组织维护

**连接 AI 助手与 Azure DevOps 的 MCP 服务器**

通过 stdio 或 Streamable HTTP 将 AI 助手接入 Azure DevOps Server（本地部署）与 Azure DevOps Services 的 MCP 服务器，暴露 13 个工具集共 77 个工具、`ado://` 资源与 MCP 事件。支持 Azure DevOps Server 2019/2020/2022、四种认证方式（pat、azure-identity、azure-cli、entra-obo）、`--toolsets` 工具范围控制与 `--read-only` 只读限制。提供交互式配置向导，可写入配置并对接 Claude Desktop、Cursor、VS Code 等客户端，含 doctor 校验命令与 Docker 部署文档。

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

- 77 个工具分布于 13 个工具集，可用 --toolsets 控制暴露范围
- 四种认证方式：pat、azure-identity、azure-cli、entra-obo
- 支持本地部署 Azure DevOps Server 2019/2020/2022 与自托管 HTTP
- 交互式 setup 向导自动检测 Git 远程并写入 ado-mcp.env 配置

## 适用场景

- 让 Claude Desktop / Cursor 等 AI 客户端操作 Azure DevOps 的 PR、CI、看板
- 本地部署 Azure DevOps Server 的团队接入 AI 助手
- 以只读模式安全暴露 DevOps 工具给 AI
- 多用户环境下通过 entra-obo 做无状态 HTTP 接入

## 场景标签

 · 领域:开发者工具/DevOps

## 证据(README 行号)

> L9: Connect AI assistants to Azure DevOps Server (on-premises) and Azure DevOps Services over stdio or Streamable HTTP. 
> L28: - **77 tools across 13 toolsets:** Scope exposure with `--toolsets` (`pr-review`, `ci-debug`, `boards`, `core`) and

## 星数曲线

```mermaid
xychart-beta
    title "Tiberriver256/mcp-server-azure-devops 星数(近 10 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-18", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 399 --> 408
    line [400, 401, 403, 404, 405, 406, 407, 406, 407, 407]
```

2026-11-14 400 → 2026-12-13 407（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `0aada8ae778e` · [字段定义](../../DATASET.md)*
