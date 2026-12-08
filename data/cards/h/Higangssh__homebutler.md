# Higangssh/homebutler

⭐ 418 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Higangssh/homebutler) · [官网](https://homebutler.dev) · 个人维护

**给 homelab 管理员报告服务器变更的单一 Go 二进制工具**

单二进制 Go 工具，通过快照对比生成服务器变更报告：容器增删与同名重建、端口易主、状态变化、磁盘变动等八类变更，按书面规则判定值得报告的内容，同类输入产出相同报告，无守护进程、无数据库，经 SSH 按需运行，不在被监控机器上常驻。附带 doctor 只读预检、备份恢复演练（backup drill）、一键部署自托管应用、Proxmox 集群查看与 Telegram 机器人。所有输出支持 --json，内置 MCP server 供 AI agent 受限访问服务器而不开放 SSH。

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

- 快照对比识别八类变更，包括同名容器被替换这类计数不变的变更
- backup drill 在隔离容器中启动备份并要求 HTTP 健康检查，验证备份可恢复
- doctor 覆盖磁盘/内存、停止容器、registry 镜像 digest 漂移、证书到期、备份卫生等，每项给出下一步命令
- 内置 MCP server 与 Telegram bot，agent 可用结构化 JSON 接口检查服务器

## 适用场景

- 定期了解服务器上哪些容器、端口、服务发生了变化
- 验证备份是否真的能恢复成可用服务
- 让 AI 助手以受限方式检查服务器状态而不给完整 SSH shell

## 场景标签

 · 领域:服务器运维/homelab 工具

## 证据(README 行号)

> L6:  A single Go binary that remembers what your server looked like last time,
> L87: - Can I let an AI assistant inspect my server without handing it a full SSH shell?
> L103: - **The judgement is a written rule, not a model.** What earns a line is in docs/report.md, and the same input giv
> L150: - **Ask from Telegram** — `/report`, `/changes`, `/doctor` and `/status` in a private chat with the bot that sends

## 星数曲线

```mermaid
xychart-beta
    title "Higangssh/homebutler 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 305 --> 428
    line [315, 343, 353, 356, 358, 360, 365, 371, 377, 380, 381, 383, 387, 391, 397, 403, 408, 409, 410, 412, 414, 415, 417, 418, 418]
```

2026-11-08 315 → 2026-12-08 418（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `4329a5ccb299` · [字段定义](../../DATASET.md)*
