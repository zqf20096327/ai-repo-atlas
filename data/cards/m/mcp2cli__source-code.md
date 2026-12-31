# mcp2cli/source-code

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mcp2cli/source-code) · [官网](https://mcp2cli.dev) · 个人维护

**把 MCP 服务器转换为可脚本化 CLI 工具的开发者适配器**

Rust 编写的命令行适配器，自动发现 MCP 服务器的 tools/resources/prompts，依据 JSON Schema 生成带类型化 --flags 的 clap CLI 命令树，无需协议知识即可在终端调用。支持 Streamable HTTP 与 Stdio 两种传输、MCP 2025-11-25 与 2026-07-28 双版本协议、OAuth 2.1 认证、--json 结构化输出、后台任务、守护进程模式与 profile 命令重命名。面向 MCP 服务器开发者（测试/一致性验证）、shell 脚本与 CI/CD 场景，供 AI agent 通过 JSON 输出调用 MCP 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现服务器能力并生成类型化 CLI 命令（JSON Schema → --flags）
- 支持 Streamable HTTP、Stdio 传输与 MCP 双版本协议实现
- --json/--output 结构化输出、退出码、--timeout/--background 面向脚本与 CI/CD
- OAuth 2.1 认证、守护进程模式、事件 sink 与 doctor/inspect 诊断

## 适用场景

- 开发 MCP 服务器时零客户端代码做健康检查与测试
- 让 AI agent 通过 --json 输出在 Python/Node 中调用 MCP 工具
- 在 CI/CD 管道中编排 MCP 操作
- 用命名配置与 symlink 管理多服务器工作流

## 场景标签

 · 领域:开发者工具/MCP 基础设施

## 证据(README 行号)

> L18: MCP (Model Context Protocol) defines a powerful standard for servers to expose tools, resources, and prompts. But i
> L27: |AI agents can't easily call MCP tools from shell|`--json` output → structured envelopes for programmatic parsing|
> L79: mcp2cli discovers → builds manifest → generates CLI → parses input → executes MCP call

## 星数曲线

```mermaid
xychart-beta
    title "mcp2cli/source-code 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-30", "2026-12-31"]
    y-axis "stars" 13 --> 19
    line [14, 15, 16, 17, 18, 18]
```

2026-12-02 14 → 2026-12-31 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5042fc380587` · [字段定义](../../DATASET.md)*
