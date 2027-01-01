# microsoft/DebugMCP

⭐ 602 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/microsoft/DebugMCP) · 组织维护

**让 AI 编码代理通过 MCP 控制真实的 VS Code 调试器**

DebugMCP 是一个 MCP 服务器，将 VS Code 调试器的能力以 17 个工具暴露给 AI 编码代理：启动/停止调试会话、断点与日志点管理、单步执行、线程与栈帧读取、变量检查与表达式求值、暂停自由运行的程序等。提供 VS Code 扩展与独立 CLI（npm 包）两种形态，CLI 直连显式配置的 DAP 适配器、无需 IDE。100% 本地运行、零配置、无凭据，支持任何 MCP 兼容助手与 VS Code 支持的语言；调试输出捕获默认关闭，仅限内存、有会话与条目上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个 MCP 工具覆盖断点、单步、变量检查、表达式求值与线程栈读取
- 独立 CLI 通过显式配置的 DAP 适配器调试，无需 VS Code
- 跨代理安装 debug-live 技能，提供系统化调试工作流指导
- 100% 本地运行、零配置、无需凭据，输出捕获默认关闭且不持久化

## 适用场景

- 让 AI 代理自主设断点、单步执行并检查变量来定位 bug
- 在单个测试用例中稳定复现断点命中（经 VS Code Testing API）
- 无 IDE 的终端环境下连接 DAP 适配器做调试
- 读取日志点消息而不中断程序运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # DebugMCP (MCP Server) - Empowering AI Agents with Operational Debugging Capabilities
> L53: DebugMCP is an MCP server that gives AI coding agents full control over the VS Code debugger. Instead of reading lo

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/DebugMCP 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 590 --> 603
    line [591, 592, 594, 593, 594, 595, 596, 597, 599, 600, 601, 602, 602]
```

2026-12-03 591 → 2027-01-01 602（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0f774162ed17` · [字段定义](../../DATASET.md)*
