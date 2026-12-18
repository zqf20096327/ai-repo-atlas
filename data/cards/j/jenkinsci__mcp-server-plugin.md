# jenkinsci/mcp-server-plugin

⭐ 122 · Java · MIT · 推送 2026-12-16 · [GitHub](https://github.com/jenkinsci/mcp-server-plugin) · [官网](https://plugins.jenkins.io/mcp-server/) · 组织维护

**让 Jenkins 成为 MCP 服务器的插件，供 LLM 应用调用**

实现 Model Context Protocol 服务端规范的 Jenkins 插件，安装后自动配置端点与工具，无需额外设置。将 Jenkins 的任务与构建功能以 MCP 工具和资源形式暴露给 MCP 客户端（如 LLM 应用或 IDE），基于 MCP Java SDK 0.17.2（规范版本 2025-06-18）。支持 SSE 与 Streamable HTTP 两种传输、健康与指标端点、空闲会话清理与优雅停机，通过系统属性与 Configuration as Code 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Jenkins 任务/构建操作封装为 MCP 工具，支持 McpServerExtension 扩展
- 支持 SSE、Streamable HTTP 与无状态端点三种传输方式
- 提供健康检查端点、连接指标与优雅停机机制
- 可配置日志行数上限与正则搜索成本预算

## 适用场景

- 让 AI 编程助手通过 MCP 读取构建日志、触发 Jenkins 构建
- 在 IDE 中以 MCP 客户端连接 CI 系统查询任务状态
- 为 LLM 应用提供站点级的任务使用指引（instructions）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2: The MCP (Model Context Protocol) Server Plugin for Jenkins implements the server-side component of the Model Context
> L7: - **Jenkins Integration**: Exposes Jenkins functionalities as MCP tools and resources.
> L25: The MCP Server plugin automatically sets up necessary endpoints and tools upon installation, requiring no additiona

## 星数曲线

```mermaid
xychart-beta
    title "jenkinsci/mcp-server-plugin 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 118 --> 123
    line [120, 121, 120, 119, 120, 121, 122, 122]
```

2026-11-19 120 → 2026-12-18 122（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ecbcf7abb300` · [字段定义](../../DATASET.md)*
