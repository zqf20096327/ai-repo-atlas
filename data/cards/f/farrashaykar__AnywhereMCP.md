# farrashaykar/AnywhereMCP

⭐ 111 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/farrashaykar/AnywhereMCP) · [官网](https://farrashaykar.github.io/AnywhereMCP/) · 个人维护

**给 AI agent 连接本地工作区的自托管 MCP 网关**

用 Rust 编写的自托管 MCP 网关，运行在保存代码签出目录的桌面机、开发服务器或 VPS 上；支持自定义 MCP 服务器与 Bearer token 的 Web 助手或本地 stdio 客户端接入。每个客户端持有独立 token 与访问范围，网关强制并发限制与工具规则；可执行任务默认拒绝，需所有者在控制台/CLI/Telegram/WhatsApp 等渠道人工审批。记忆与交接存于工作区私有 SQLite，支持关键词/语义/混合搜索。此构建面向单所有者与单一可信签出，监听默认绑定 loopback。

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

- 每客户端独立 Bearer token、生命周期与访问范围，并发与工具规则由网关强制
- Ask 类请求需人工审批（控制台/CLI/Telegram/WhatsApp/webhook/ntfy），agent 不能自批
- 工作区私有 SQLite 记忆与交接，支持关键词/语义/混合搜索
- Kill switch 一键撤销全部 token 并停用调度与连接器

## 适用场景

- 让基于浏览器的 coding agent 通过隧道访问开发机上的签出
- 审核 agent 的编辑请求并比较版本、按需回滚
- 在会话间保存交接笔记供下一个 agent 读取
- 从手机审批 agent 的文件读取与 Git 摘要请求

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: Run a Rust gateway on the desktop, development server or VPS that holds your
> L16: Give a reviewer access to Git summaries, let a coding agent request edits,
> L50: The gateway binds its MCP listener (`:8931`) and owner API (`:8932`) to

## 星数曲线

```mermaid
xychart-beta
    title "farrashaykar/AnywhereMCP 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 99 --> 112
    line [100, 101, 106, 111]
```

2026-12-26 100 → 2026-12-30 111（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `90f4b027d5e7` · [字段定义](../../DATASET.md)*
