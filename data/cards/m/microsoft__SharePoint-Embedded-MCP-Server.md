# microsoft/SharePoint-Embedded-MCP-Server

⭐ 16 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/microsoft/SharePoint-Embedded-MCP-Server) · 组织维护

**让 MCP 客户端用自然语言管理 SharePoint Embedded 资源的服务器**

微软发布的 Model Context Protocol 服务器，面向使用 VS Code Copilot、Claude Desktop、Cursor、Claude Code 等 MCP 客户端的开发者，通过 40 个工具以自然语言完成 SharePoint Embedded 的应用注册、容器类型与容器配置、计费设置、参考架构脚手架、本地运行与 azd 部署，以及可选的文件内容操作和文档检索。以 npm 包通过 npx 运行，无需全局安装；默认 Bootstrap 模式依赖 Azure CLI 登录，处于 Preview 阶段，配置可能产生 Azure 费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 暴露 40 个 MCP 工具，覆盖资源开通、计费、脚手架、部署与内容操作全流程
- 支持 VS Code、Cursor、Claude Desktop、Claude Code、Codex CLI 等客户端的一键或命令行接入
- 提供 --read-only 与 --tools 配置文件限制可暴露的工具范围
- 文档工具代理 Microsoft Learn MCP 检索官方 SPE/Graph 文档

## 适用场景

- 用自然语言开通和配置 SharePoint Embedded 应用与容器
- 从对话中脚手架参考架构并部署到 Azure
- 以只读模式让 AI 客户端安全地查询资源状态
- 检索 SharePoint Embedded 官方文档作为开发参考

## 场景标签

 · 领域:云资源管理/开发者工具

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server for SharePoint Embedded. Lets any MCP-compatible AI client (VS Code Copilot, C
> L23: The server exposes **40 tools**, plus an MCP **Prompt** (`provision_spe_app`) and **Resources** (reference architec

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SharePoint-Embedded-MCP-Server 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-19", "2026-12-29"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-11-30 14 → 2026-12-29 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fc76d49130f6` · [字段定义](../../DATASET.md)*
