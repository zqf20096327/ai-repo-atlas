# farrashaykar/AnywhereMCP

⭐ 116 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/farrashaykar/AnywhereMCP) · [官网](https://farrashaykar.github.io/AnywhereMCP/) · 个人维护

**自托管 MCP 网关：让远程 AI 助手受控访问你的机器**

用 Rust 编写的自托管 MCP 网关，为远程 AI 助手提供对本地开发机/服务器工作区的受限访问：每个客户端持有带租期与作用域的 Bearer token，工具规则分 Allow/Ask/Deny 三级，Ask 类请求需所有者人工批准，全部调用记入审计账本。批准可通过桌面控制台、CLI、Telegram、WhatsApp、webhook 或 ntfy 送达。内置 SQLite 记忆存储（关键词/语义/混合搜索）、任务调度、连接器与 Rust SDK。v2.0.0 移除浏览器控制台，改为 Tauri 桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每客户端独立 token，Allow/Ask/Deny 工具规则与人类审批队列
- 审批通道覆盖控制台、CLI、Telegram、WhatsApp、webhook、ntfy
- SQLite 记忆库支持关键词、语义与混合搜索及本地模型
- kill switch 一键吊销全部 token 并停用任务、通道与虚拟桌面

## 适用场景

- 让托管 AI agent 在不直接拿到 shell 的前提下操作我的代码仓库
- 写操作前需要在手机上人工确认并保留审计记录
- 给不同客户端分配不同工具权限与并发上限

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  A self-hosted MCP gateway for remote AI assistants. Each client gets its own scoped token, tool rules decide what r
> L55: Every call carries an agent token. The gateway checks the token lease, the connection scope and the tool rule befor
> L93: The gateway needs current stable Rust with Cargo and a C compiler for bundled SQLite. Node.js 24 with npm is only n

## 星数曲线

```mermaid
xychart-beta
    title "farrashaykar/AnywhereMCP 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 99 --> 117
    line [100, 101, 106, 111, 114, 116]
```

2026-12-26 100 → 2027-01-01 116（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b7fb4f0dac79` · [字段定义](../../DATASET.md)*
