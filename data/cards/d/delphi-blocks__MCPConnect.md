# delphi-blocks/MCPConnect

⭐ 49 · Pascal · MIT · 推送 2026-12-06 · [GitHub](https://github.com/delphi-blocks/MCPConnect) · [官网](https://mcpconnect.delphiblocks.dev/) · 组织维护

**给 Delphi 开发者提供构建 MCP 服务器 的属性驱动框架**

MCPConnect 是一个以 Embarcadero Delphi 编写 Model Context Protocol (MCP) 服务端的框架，通过属性（Attributes）标注标准 Delphi 类与方法，将既有业务逻辑转换为提供 Tools、Resources、Prompts 的协议服务组件。内置 HTTP（WebBroker、Indy）与 STDIO 传输、会话管理、OAuth 2.1 持有者令牌认证（含 JWKS 与元数据代理），并自动生成 MCP 端点与序列化路由。面向 Delphi 开发者，附带 Claude Code 插件用于脚手架生成。规范版本 2026-07-28 支持在开发分支中开发中。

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

- 以 [McpTool] 等属性标注标准 Delphi 类即可生成 MCP 端点
- 内置 HTTP（WebBroker、Indy）与 STDIO 两种传输
- 内置 OAuth 2.1 认证、JWKS 密钥管理与会话管理
- WebMCP 支持向浏览器内 AI agent 暴露工具

## 适用场景

- 用 Delphi 将既有业务逻辑封装为 MCP 服务器供 LLM 调用
- 为 Delphi 服务添加 Tools/Resources/Prompts 协议能力
- 需要 OAuth 2.1 与会话管理的 MCP 服务端部署

## 场景标签

 · 领域:LLM 基础设施/MCP 工具链

## 证据(README 行号)

> L5: **A powerful, attribute-driven framework for building Model Context Protocol (MCP) Servers in Delphi.**
> L33: **Delphi MCP Connect (MCPConnect)** is a lightweight yet robust framework designed to drastically simplify the crea
> L22: The Model Context Protocol (MCP) is an open standard for connecting large language models (LLMs) to external tools 

## 星数曲线

```mermaid
xychart-beta
    title "delphi-blocks/MCPConnect 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-20", "2026-12-07"]
    y-axis "stars" 42 --> 50
    line [43, 46, 47, 48, 49, 49]
```

2026-11-07 43 → 2026-12-07 49（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `560e54277cc3` · [字段定义](../../DATASET.md)*
