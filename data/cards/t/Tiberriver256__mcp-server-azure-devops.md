# Tiberriver256/mcp-server-azure-devops

⭐ 407 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Tiberriver256/mcp-server-azure-devops) · 组织维护

**将 AI 助手接入 Azure DevOps 的 MCP 服务器**

社区维护的 Model Context Protocol 服务器，通过 stdio 或 Streamable HTTP 将 AI 助手连接到 Azure DevOps Services（云）与 Azure DevOps Server（本地部署 2019/2020/2022），暴露 77 个工具、13 个工具集、`ado://` 资源 URI 与 MCP 事件，覆盖工作项、拉取请求、流水线、仓库、Wiki、测试计划等。支持 PAT、Azure Identity、Azure CLI、Entra ID OBO 四种认证；提供工具集过滤、命名预设与 fail-closed 只读模式，默认启用提示注入 Spotlighting。官方说明微软另维护官方服务器，云端场景建议优先使用官方版。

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

- 77 个工具、13 个工具集，覆盖工作项/PR/流水线/测试计划等
- 支持 Azure DevOps Server 本地部署版本（2019/2020/2022）
- 四种认证方式含 Entra ID on-behalf-of，适配多用户 HTTP 部署
- 工具集过滤、命名预设与 fail-closed 只读模式

## 适用场景

- 在 Claude Desktop/Cursor/VS Code 中用自然语言操作 Azure DevOps 工作项与 PR
- 本地部署 Azure DevOps Server 的团队让 AI 助手访问集合
- 用只读预设让 AI 助手做 PR 审查或 CI 调试

## 场景标签

 · 领域:开发工具/DevOps

## 证据(README 行号)

> L3: Connect AI assistants to Azure DevOps Services and Azure DevOps Server over stdio or Streamable HTTP. This Model Con
> L5: > **Official server versus community server:** Microsoft maintains the official Azure DevOps MCP server at microsoft

## 星数曲线

```mermaid
xychart-beta
    title "Tiberriver256/mcp-server-azure-devops 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-18", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 396 --> 408
    line [397, 399, 400, 401, 403, 404, 405, 406, 407, 407]
```

2026-11-07 397 → 2026-12-07 407（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `444b01253973` · [字段定义](../../DATASET.md)*
