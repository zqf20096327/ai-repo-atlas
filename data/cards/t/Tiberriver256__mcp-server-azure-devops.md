# Tiberriver256/mcp-server-azure-devops

⭐ 407 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Tiberriver256/mcp-server-azure-devops) · 组织维护

**让 AI 助手通过 MCP 操作 Azure DevOps 的服务器**

实现 Model Context Protocol 的服务器，充当 AI 助手与 Azure DevOps API 之间的桥接层，提供 77 个工具、13 个工具集，覆盖项目、工作项、仓库、PR、流水线、Wiki、测试计划、OData 分析与实时事件等操作。支持 stdio 与 Streamable HTTP 两种传输、PAT/Azure Identity/Azure CLI 三种认证，本地部署版仅支持 PAT；提供工具过滤、预设（pr-review/ci-debug 等）、只读模式与默认开启的 Spotlighting 提示注入防护。可经 npx 运行发布包，也可从源码构建，README 提示官方版由 Microsoft 维护，本项目定位覆盖 on-prem 旧版本等场景。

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

- 77 个工具、13 个工具集覆盖 Azure DevOps 主要资源域
- stdio 与 Streamable HTTP 双传输，支持 Docker 打包
- 工具过滤/预设/只读模式，Spotlighting 防提示注入默认开启
- 支持云端 Azure DevOps Services 与本地部署的 Azure DevOps Server

## 适用场景

- 在 Claude Desktop/Cursor 中用自然语言管理工作项、PR 与流水线
- 以只读模式接入，阻止 AI 触发任何状态变更
- 为本地部署的 Azure DevOps Server 提供旧版本 MCP 支持
- 用 pr-review、ci-debug 等预设缩减工具集以适配客户端工具数量限制

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server implementation for Azure DevOps, allowing AI assistants to interact with Azure
> L11: This server implements the Model Context Protocol (MCP) for Azure DevOps, enabling AI assistants like Claude to int
> L21: The server is structured around the Model Context Protocol (MCP) for communicating with AI assistants. It provides 

## 星数曲线

```mermaid
xychart-beta
    title "Tiberriver256/mcp-server-azure-devops 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-18", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 396 --> 408
    line [398, 397, 399, 400, 401, 403, 404, 405, 406, 407]
```

2026-11-02 398 → 2026-12-05 407（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c911fc0881dd` · [字段定义](../../DATASET.md)*
