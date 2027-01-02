# farrashaykar/AnywhereMCP

⭐ 116 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/farrashaykar/AnywhereMCP) · [官网](https://farrashaykar.github.io/AnywhereMCP/) · 个人维护

**自托管 MCP 网关：让 AI 助手受控访问本机，带人工审批与审计**

Rust 编写的自托管 MCP 网关，为远程 AI 助手提供对开发者机器/服务器工作区的受控访问。每个客户端持有独立 Bearer token（含期限、模式、工具/任务范围与并发上限），工具规则分 Allow/Ask/Deny 三档，Ask 级调用需所有者在桌面控制台、CLI 或 Telegram/WhatsApp/webhook/ntfy 渠道审批，代理无法自批；全部决策写入审计账本。内置会话记忆（SQLite，关键词/语义/混合检索）、定时任务、连接器、Linux 虚拟桌面、kill switch，并提供 Rust SDK。支持 MCP Registry 列名；v2.0.0 移除浏览器控制台，改由 Tauri 桌面应用承载。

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

- 每客户端独立 token + Allow/Ask/Deny 工具规则，Ask 需所有者人工审批
- Telegram/WhatsApp/签名 webhook/ntfy 审批渠道，首次决定生效
- 审计账本记录每次调用；kill switch 可撤销全部 token 并锁定
- 会话记忆（SQLite 语义/混合检索）、定时任务、Rust SDK 与虚拟桌面

## 适用场景

- 让远程托管的 AI 代理安全访问我电脑上的代码仓库，敏感写操作由我审批
- 离开电脑时通过 Telegram 手机审批代理的写请求
- 审计记录每次 AI 助手对工作区做了什么，需要时一键回滚

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  A self-hosted MCP gateway for remote AI assistants. Each client gets its own scoped token, tool rules decide what r
> L64: |Owner approvals|Requests marked Ask wait in the console or CLI, or arrive through Telegram, WhatsApp Business, a s

## 星数曲线

```mermaid
xychart-beta
    title "farrashaykar/AnywhereMCP 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 99 --> 117
    line [100, 101, 106, 111, 114, 116, 116]
```

2026-12-26 100 → 2027-01-02 116（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `489fa3770963` · [字段定义](../../DATASET.md)*
