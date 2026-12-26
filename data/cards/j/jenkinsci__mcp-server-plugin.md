# jenkinsci/mcp-server-plugin

⭐ 122 · Java · MIT · 推送 2026-12-18 · [GitHub](https://github.com/jenkinsci/mcp-server-plugin) · [官网](https://plugins.jenkins.io/mcp-server/) · 组织维护

**让 Jenkins 以 MCP 服务器形式向 LLM 客户端暴露构建上下文与工具**

Jenkins 插件，实现 Model Context Protocol 的服务器端：安装后自动开放 /mcp-server/mcp（Streamable HTTP）、/stateless 与 /sse 三类端点，把 Jenkins 任务与构建操作封装为 MCP 工具与资源，供 LLM 应用或 IDE 等 MCP 客户端调用。基于 MCP Java SDK 2.2.1，支持多协议版本共存；提供 server instructions 配置（含 JCasC）、构建日志搜索的预算与超时限制、Origin 校验、keep-alive、空闲会话回收、健康检查与指标端点、优雅停机等运维机制。匿名访问跳过 CSRF 的开关被标注为削弱防护。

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

- 将 Jenkins 任务与构建操作暴露为 MCP 工具与资源，安装后无需额外配置
- 支持 Streamable HTTP、Stateless、SSE 三类端点及多版本 MCP 协议
- 提供构建日志正则搜索的读取预算、超时与行数上限等资源限制
- 内置健康检查、连接指标、keep-alive、空闲会话回收与优雅停机

## 适用场景

- 让 IDE 或 LLM 客户端读取并操作 Jenkins 的任务与构建
- 为 CI Jenkins 配置站点级指引文本供模型上下文使用
- 生产环境中监控 MCP 连接数与健康状态并实现平滑重启

## 场景标签

 · 领域:DevOps/CI 工具链

## 证据(README 行号)

> L2: The MCP (Model Context Protocol) Server Plugin for Jenkins implements the server-side component of the Model Context
> L7: - **Jenkins Integration**: Exposes Jenkins functionalities as MCP tools and resources.
> L13: 2. **DefaultMcpServer**: Implements `McpServerExtension`, providing default tools for interacting with Jenkins jobs

## 星数曲线

```mermaid
xychart-beta
    title "jenkinsci/mcp-server-plugin 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-04", "2026-12-06", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-26"]
    y-axis "stars" 118 --> 123
    line [120, 121, 120, 119, 120, 121, 122, 122]
```

2026-11-27 120 → 2026-12-26 122（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8fd15a21f491` · [字段定义](../../DATASET.md)*
