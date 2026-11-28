# go-delve/mcp-dap-server

⭐ 109 · Go · MIT · 推送 2026-11-03 · [GitHub](https://github.com/go-delve/mcp-dap-server) · 组织维护

**让 AI Agent 通过 MCP 调试运行中程序的 DAP 服务器**

以 Go 编写的 MCP 服务器，在 MCP 客户端与 DAP 兼容调试器之间充当桥接，使 AI Agent 能程序化控制调试会话。提供 13 个工具覆盖启动/停止会话、行级与函数断点、执行控制（continue/step/pause）、栈与变量检查、表达式求值、附加运行进程、core dump 调试与反汇编。通过 stdio 传输供客户端按需启动，支持 Delve 与 GDB 后端；README 提示调试器可改动或终止被调试程序，要求在最小权限账户下仅用于可信单用户客户端。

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

- 13 个 MCP 工具覆盖完整调试操作（断点、执行控制、状态检查、求值）
- debug 工具统一支持 source/binary/core/attach 四种模式
- 执行控制工具返回完整上下文（位置、栈、变量）
- 支持 Delve 与 GDB 后端及反汇编查看

## 适用场景

- 让 AI Agent 自主调试 Go 程序并定位崩溃点
- 分析 core dump 文件排查线上故障
- 附加到运行中的进程做实时状态检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server that provides debugging capabilities through the Debug Adapter Protocol (DAP).
> L7: The MCP DAP Server acts as a bridge between MCP clients and DAP-compatible debuggers, allowing programmatic control 
> L52: The server uses stdio transport, allowing AI agents to spawn it on-demand. Configure your MCP client with the path 

## 星数曲线

```mermaid
xychart-beta
    title "go-delve/mcp-dap-server 星数(近 8 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-28"]
    y-axis "stars" 104 --> 110
    line [105, 106, 105, 106, 107, 108, 109, 109]
```

2026-10-26 105 → 2026-11-28 109（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `88e64ed298e1` · [字段定义](../../DATASET.md)*
