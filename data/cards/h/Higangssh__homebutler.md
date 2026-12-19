# Higangssh/homebutler

⭐ 430 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Higangssh/homebutler) · [官网](https://homebutler.dev) · 个人维护

**给 homelab 用户的单二进制服务器变更检测与运维工具，内置 MCP 供 AI agent 查询**

单个 Go 二进制的服务器运维工具：通过快照对比生成'什么变了'的报告，将变更归纳为八类（gone/new/replaced/image/state/port/disk/skipped），判定规则是书面规则而非模型。支持 doctor 只读体检、backup drill 在隔离容器中验证备份可恢复、Proxmox 集群查看、Telegram 机器人交互；通过 SSH 执行、无守护进程、无数据库。对 AI agent 提供 MCP 接口与 --json 输出，Telegram 问答可选用 Anthropic/OpenAI/Ollama 模型，操作需用户批准并记录审计日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 快照对比生成八类变更报告，规则可查、结果确定
- backup drill 启动备份副本并要求 HTTP 健康检查通过
- 内置 MCP server 与全命令 --json 输出供 agent 使用
- 无守护进程、无数据库，经 SSH 运行，不安装代理

## 适用场景

- 排查 3 AM 服务重启、端口易主等容器变更
- 让 AI 助手查看服务器状态而不给完整 SSH 权限
- 验证备份真的可恢复
- 管理 Proxmox 节点与来宾虚拟机

## 场景标签

 · 领域:运维工具/homelab

## 证据(README 行号)

> L89: No daemon required, no database. Run it from a terminal, cron, a web dashboard you start when you want one, or an A
> L103: - **The judgement is a written rule, not a model.** What earns a line is in docs/report.md, and the same input giv
> L150: - **Ask from Telegram** — `/report`, `/changes`, `/doctor` and `/status` in a private chat with the bot that sends

## 星数曲线

```mermaid
xychart-beta
    title "Higangssh/homebutler 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 377 --> 434
    line [381, 383, 387, 391, 397, 403, 408, 409, 410, 412, 414, 415, 417, 418, 419, 423, 425, 426, 429, 430, 430]
```

2026-11-20 381 → 2026-12-19 430（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d4f3c4d00f8d` · [字段定义](../../DATASET.md)*
