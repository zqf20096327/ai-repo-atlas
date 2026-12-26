# farrashaykar/AnywhereMCP

⭐ 100 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/farrashaykar/AnywhereMCP) · 个人维护

**自托管 MCP 网关：让 AI agent 安全访问你的开发机与服务器**

用 Rust 编写的轻量级自托管 MCP 网关，运行在持有代码检出、开发服务器或 VPS 的主机上，通过安全隧道将支持自定义 MCP 服务器的网页或桌面客户端连接到本机。机制包括：每客户端独立 token、token 有效期与并发数配置、默认只读的工具规则、写操作与作业的人工审批（支持 Telegram/WhatsApp/webhook/ntfy 渠道）、kill switch 一键吊销、共享记忆与 handoff、可注册的定时作业、虚拟桌面控制。单属主单检出，控制台仅监听 loopback，不提供公共中继。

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

- 每个客户端独立 token，支持有效期、并发与工具规则配置
- 写操作与可执行作业默认需人工审批，可经聊天渠道批准
- 共享记忆、handoff、语义/混合搜索（可选嵌入模型）
- kill switch 吊销全部 token 且重启后仍生效

## 适用场景

- 让编码 agent 请求修改代码，由人工在本地控制台审批
- 给代码评审者提供只读的 Git 摘要与文件访问
- 在聊天工具上用手机快速批准或拒绝 agent 请求
- 注册可重复执行的构建作业并按间隔运行

## 场景标签

`代码审查` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Run a Rust gateway on the desktop, development server or VPS that holds your
> L11: checkout. Connect a web-based assistant that supports custom MCP servers and
> L16: Give a reviewer access to Git summaries, let a coding agent request edits,


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e47000be7a5a` · [字段定义](../../DATASET.md)*
