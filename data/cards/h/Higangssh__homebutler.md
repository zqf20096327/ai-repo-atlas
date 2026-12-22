# Higangssh/homebutler

⭐ 435 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Higangssh/homebutler) · [官网](https://homebutler.dev) · 个人维护

**给 homelab 管理者汇报服务器增量变化的单二进制运维工具，内置 MCP**

单个 Go 二进制的 homelab 运维工具：以快照对比方式生成变更报告（容器增删、同名容器被替换、端口易主、磁盘变化等八类变更），通过 SSH 运行无需在被监控机器上部署守护进程或数据库。提供 doctor 只读体检、backup drill 备份可恢复性验证（隔离容器启动加 HTTP 健康检查）、应用一键部署、Proxmox 集群查看、Telegram 机器人查询。判定规则以书面规则而非模型实现，全部输出可附 JSON 供 agent 分支处理，内置 MCP server 供 AI agent 以受限接口查看服务器。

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

- 快照对比生成八类变更报告，同名容器替换也能识别
- backup drill 在隔离容器中启动备份并要求 HTTP 健康检查
- 内置 MCP server，AI agent 可无 SSH 地以结构化方式查看服务器
- Telegram 机器人支持模型选择（Anthropic/OpenAI/Ollama）并带审批与审计日志

## 适用场景

- 定期用 cron 生成服务器变更报告，发现静默的容器替换与端口冲突
- 验证备份归档是否真的可以恢复
- 让 AI 助手以受限方式检查服务器状态而非开放完整 SSH

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L103: - **The judgement is a written rule, not a model.** What earns a line is in docs/report.md, and the same input giv
> L153: - **Use it anywhere** — CLI, JSON, web dashboard, or MCP for AI agents without giving them SSH

## 星数曲线

```mermaid
xychart-beta
    title "Higangssh/homebutler 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 387 --> 439
    line [391, 397, 403, 408, 409, 410, 412, 414, 415, 417, 418, 419, 423, 425, 426, 429, 430, 432, 434, 435]
```

2026-11-23 391 → 2026-12-22 435（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `06ea95cf9931` · [字段定义](../../DATASET.md)*
