# farrashaykar/AnywhereMCP

⭐ 114 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/farrashaykar/AnywhereMCP) · [官网](https://farrashaykar.github.io/AnywhereMCP/) · 个人维护

**自托管 MCP 网关：让远程 AI 助手受控访问你的机器**

以 Rust 编写的自托管 MCP 网关，为远程 AI 助手提供对开发机或服务器工作区的受控访问。每个客户端持有独立的带作用域 Bearer token，工具规则分为 Allow（直接执行）、Ask（等待所有者批准）、Deny（直接拒绝），所有决策写入审计账本。批准可通过桌面控制台、CLI 或 Telegram/WhatsApp/webhook/ntfy 通道完成；另提供 token 租期、并发上限、kill switch、SQLite 记忆、定时任务与 Rust SDK。MIT 许可，提供 npm 安装器、发布二进制与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每客户端独立 token 与 Allow/Ask/Deny 工具规则，Ask 等待所有者人工批准
- 审计账本记录每次调用的决策结果，写入不可绕过
- Telegram、WhatsApp、webhook、ntfy 远程批准通道，首个决定生效
- kill switch 一键吊销全部 token 并停用任务与通道

## 适用场景

- 让托管 AI 助手安全地操作本机代码仓库
- 远程通过手机批准或拒绝代理的写操作请求
- 为多个 AI 客户端分配不同作用域的访问权限

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L7:  A self-hosted MCP gateway for remote AI assistants. Each client gets its own scoped token, tool rules decide what r
> L53: Every call carries an agent token. The gateway checks the token lease, the connection scope and the tool rule befor
> L164: |Remote HTTP client|Your HTTPS hostname plus `/mcp`|Bearer agent token|

## 星数曲线

```mermaid
xychart-beta
    title "farrashaykar/AnywhereMCP 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 99 --> 115
    line [100, 101, 106, 111, 114]
```

2026-12-26 100 → 2026-12-31 114（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3a8f4edfdb11` · [字段定义](../../DATASET.md)*
