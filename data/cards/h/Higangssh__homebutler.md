# Higangssh/homebutler

⭐ 417 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Higangssh/homebutler) · [官网](https://homebutler.dev) · 个人维护 · 中文 README

**给 homelab 管理员的变更检测报告工具，内置 MCP**

单个 Go 二进制的家庭服务器运维工具：对比上次快照生成报告，指出值得关注的变更（容器替换、端口换主、状态翻转等八类），无守护进程、无数据库、不道被监控机器上常驻。提供 doctor 体检、备份恢复演练（boot 归档并要求 HTTP 健康检查）、应用一键部署、Proxmox 集群查看。判定规则为书面规则而非模型（L103）；另通过 MCP 服务与 Telegram bot 让 AI agent 以结构化 JSON 访问服务器而无需 SSH，模型可选 Anthropic/OpenAI/本地 Ollama。安装脚本与 Homebrew 覆盖 macOS/Linux，Windows 下载 zip。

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

- 快照对比检测八类变更，同一 kind 字段供 agent 用 --json 分支
- backup drill 以隔离容器启动备份并要求 HTTP 健康检查
- 内置 MCP server，AI agent 可查询服务器而无需 SSH
- 无守护进程、无数据库，经 SSH 按需运行

## 适用场景

- 发现同名容器被悄悄重建替换而计数不变的情况
- 用 cron 定期验证备份真的能恢复
- 让 AI 助手以受限方式查看服务器状态
- 检查证书到期、磁盘压力、停止的容器等隐患

## 场景标签

 · 领域:运维/基础设施工具

## 证据(README 行号)

> L6:  A single Go binary that remembers what your server looked like last time,
> L103: - **The judgement is a written rule, not a model.** What earns a line is in docs/report.md, and the same input giv
> L153: - **Use it anywhere** — CLI, JSON, web dashboard, or MCP for AI agents without giving them SSH

## 星数曲线

```mermaid
xychart-beta
    title "Higangssh/homebutler 星数(近 25 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 294 --> 428
    line [305, 315, 343, 353, 356, 358, 360, 365, 371, 377, 380, 381, 383, 387, 391, 397, 403, 408, 409, 410, 412, 414, 415, 417, 417]
```

2026-11-06 305 → 2026-12-06 417（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `e89304900740` · [字段定义](../../DATASET.md)*
