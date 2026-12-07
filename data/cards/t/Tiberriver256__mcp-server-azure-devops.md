# Tiberriver256/mcp-server-azure-devops

⭐ 407 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Tiberriver256/mcp-server-azure-devops) · 组织维护

**将 AI 助手接入 Azure DevOps 的 MCP 服务器**

通过 stdio 或 Streamable HTTP 连接 AI 助手与 Azure DevOps Server（本地部署）及 Azure DevOps Services，暴露 13 个工具集共 77 个工具、ado:// 资源与 MCP 事件。提供交互式初始化向导：检测 Git remote、在线校验连接、生成 ado-mcp.env 配置文件，并写入 Claude Desktop、Cursor、VS Code、Claude Code 或 Docker 的 --config。支持 pat、azure-identity、azure-cli、entra-obo 四种认证方式，提供 --read-only 工具范围限定。需 Node.js >=24.0.0。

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

- 77 个工具、13 个工具集，支持 --toolsets 按需暴露与 fail-closed --read-only
- 面向本地部署：支持 Azure DevOps Server 2019/2020/2022 及 /tfs 与非 /tfs 集合 URL
- 四种认证方式：pat、azure-identity、azure-cli、entra-obo
- 交互式 init 向导与 doctor 配置校验命令

## 适用场景

- 让 AI 助手读写 Azure DevOps 的 PR、CI、Boards 等工作内容
- 本地部署 Azure DevOps Server 2019-2022 环境接入 AI 助手
- 通过 HTTP 自托管方式为多用户提供无状态 MCP 服务
- 以只读模式安全地暴露项目工具给 AI 客户端

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Connect AI assistants to Azure DevOps Server (on-premises) and Azure DevOps Services over stdio or Streamable HTTP. 
> L26: - **77 tools across 13 toolsets:** Scope exposure with `--toolsets` (`pr-review`, `ci-debug`, `boards`, `core`) and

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `a726b97abc0e` · [字段定义](../../DATASET.md)*
