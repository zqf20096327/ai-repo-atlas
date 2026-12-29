# DankyoDev/arch-mcp-server

⭐ 3 · TypeScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/DankyoDev/arch-mcp-server) · [官网](https://www.npmjs.com/package/arch-mcp-server) · 个人维护

**让 agent 通过 SSH 管理 Linux/Arch 主机的 MCP 服务器**

面向 agent 管理 Linux 主机（对 Arch 一等支持）的 MCP 服务器，覆盖系统状态、systemd、journal、软件包、网络、磁盘、硬件、启动、会话与安全等 113 个类型化工具，默认只读，写操作需两步确认令牌，并带进程拒绝清单、速率限制与 JSONL 审计。需 Node >= 20 构建，配置走环境变量，支持 stdio 及可选 HTTP 传输，提供 OpenCode、Claude Desktop、Cursor 等客户端的接入配置示例。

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

- 113 个类型化工具，输出紧凑 JSON 以控制上下文占用
- 默认只读；写操作需 ARCH_MCP_MODE=write 加两步确认令牌
- 进程拒绝清单、30 次/分钟速率限制与 JSONL 审计日志
- core/readonly/full 三档工具档案与按需加载的 Code Mode

## 适用场景

- 让 AI agent 通过 MCP 远程诊断与运维 Arch/Linux 服务器
- homelab 场景下用自然语言 agent 管理 systemd 服务与容器
- 需要只读模式安全巡检主机状态与日志

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: An MCP server for administering a Linux host (with first-class Arch support) from an agent:
> L13: This is not an `ssh` wrapper. It is a layer of **tasks**: every tool returns compact,

## 星数曲线

```mermaid
xychart-beta
    title "DankyoDev/arch-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8026a1e1220a` · [字段定义](../../DATASET.md)*
