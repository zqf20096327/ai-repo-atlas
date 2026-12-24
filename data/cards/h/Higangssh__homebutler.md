# Higangssh/homebutler

⭐ 440 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Higangssh/homebutler) · [官网](https://homebutler.dev) · 个人维护

**自托管服务器的变更报告工具：告诉用户上次以来什么变了、是否值得关注**

单一 Go 二进制的 homelab 运维工具：对服务器做快照并与上次对比，输出按 8 种变更类型（gone/new/replaced/state/port/disk 等）分类的报告与 --json 输出；无守护进程、无数据库，通过 SSH 按需运行且不在被管机器上驻留。附带 backup drill 在隔离容器中验证备份可恢复、doctor 只读体检、一键安装/可回滚更新 Docker 应用、Telegram 机器人（可选接入用户选择的模型）、以及供 AI agent 使用的 MCP server 与结构化接口。判定规则是写死的规则而非模型。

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

- 快照对比报告，8 种变更类型分类，JSON 与人类可读输出同构
- backup drill 启动备份副本并要求 HTTP 健康检查通过才判定备份有效
- MCP server 与 --json 接口，供 AI agent 在不授予 SSH 的情况下检查服务器
- homebutler actions 记录自身操作来源（MCP/聊天/CLI/告警规则）

## 适用场景

- 弄清端口被哪个容器占用、服务为何在凌晨重启
- 定期用 cron 验证备份真的能恢复
- 让 AI 助手检查服务器状态而不开放完整 shell
- 一键安装 Uptime Kuma/Jellyfin 等自托管应用并可回滚更新

## 场景标签

 · 领域:DevOps/服务器运维

## 证据(README 行号)

> L90: No daemon required, no database. Run it from a terminal, cron, a web dashboard you start when you want one, or an A
> L104: - **The judgement is a written rule, not a model.** What earns a line is in docs/report.md, and the same input giv
> L157: - **Use it anywhere** — CLI, JSON, web dashboard, or MCP for AI agents without giving them SSH (what an agent may 

## 星数曲线

```mermaid
xychart-beta
    title "Higangssh/homebutler 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 393 --> 444
    line [397, 403, 408, 409, 410, 412, 414, 415, 417, 418, 419, 423, 425, 426, 429, 430, 432, 434, 435, 436, 440]
```

2026-11-25 397 → 2026-12-24 440（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `062b195b4aa0` · [字段定义](../../DATASET.md)*
