# Higangssh/homebutler

⭐ 436 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Higangssh/homebutler) · [官网](https://homebutler.dev) · 个人维护

**为 homelab 用户报告服务器值得关注的变更**

单个 Go 二进制的家庭服务器变更检测与运维工具：记录快照并对比上次状态，按 8 种变更类型（gone/new/replaced 等）输出报告与 JSON，覆盖容器、端口、进程、磁盘等；附带 doctor 健康检查、备份恢复演练（隔离容器内启动并要求 HTTP 健康检查）、应用一键部署、Proxmox 集群查看与 Telegram 查询。变更判定为书面规则而非模型，无守护进程、无数据库，通过 SSH 在被管机器上按需运行，内置 MCP server 供 AI agent 以结构化方式访问。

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

- 快照对比生成变更报告，8 种变更类型并输出 --json
- backup drill 在隔离容器中启动备份并要求 HTTP 健康检查
- doctor 只读预检：磁盘、停机容器、证书到期、备份卫生等
- 内置 MCP server，AI agent 无需 SSH 即可查询服务器

## 适用场景

- cron 定期运行 report，了解自上次以来服务器哪些东西变了
- 验证备份归档是否真的能恢复启动
- 让 AI 助手以受限方式查看服务器状态而不开放完整 shell

## 场景标签

 · 领域:服务器运维/homelab 工具

## 证据(README 行号)

> L6:  A single Go binary that remembers what your server looked like last time,
> L103: - **The judgement is a written rule, not a model.** What earns a line is in docs/report.md, and the same input giv
> L153: - **Use it anywhere** — CLI, JSON, web dashboard, or MCP for AI agents without giving them SSH

## 星数曲线

```mermaid
xychart-beta
    title "Higangssh/homebutler 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 387 --> 440
    line [391, 397, 403, 408, 409, 410, 412, 414, 415, 417, 418, 419, 423, 425, 426, 429, 430, 432, 434, 435, 436]
```

2026-11-24 391 → 2026-12-23 436（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `06c17de8a9fc` · [字段定义](../../DATASET.md)*
