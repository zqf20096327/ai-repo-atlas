# Higangssh/homebutler

⭐ 440 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Higangssh/homebutler) · [官网](https://homebutler.dev) · 个人维护

**给 homelab 用户报告服务器变化并内置 MCP 供 agent 查询**

单个 Go 二进制的服务器变化检测与运维工具：对快照做差分，报告容器增删、端口归属变化、进程重启等八类变化，附带备份恢复演练、doctor 只读体检、应用一键安装与回滚、Proxmox 集群查看。无守护进程、无数据库，被监控机器上不驻留任何东西。所有输出均有 --json 形式，并内置 MCP server，可让 AI agent 通过结构化接口而非 SSH 检查服务器；判断规则为书面规则而非模型。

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

- 八类结构化变化报告（gone/new/replaced/port 等），JSON 字段同名
- backup drill 启动备份副本并通过 HTTP 健康检查验证可恢复性
- 内置 MCP server，agent 无需 SSH 即可查询；聊天回复可接 Anthropic/OpenAI/Ollama
- 无守护进程、无数据库，SSH 按需执行

## 适用场景

- 回答“这次自上次报告后服务器上什么变了”
- 用 cron 定期验证备份真的能恢复
- 让 AI 助手受限地检查服务器状态
- doctor 体检磁盘、证书过期、公开端口等隐患

## 场景标签

 · 领域:服务器运维/自托管工具

## 证据(README 行号)

> L90: No daemon required, no database. Run it from a terminal, cron, a web dashboard you start when you want one, or an A
> L104: - **The judgement is a written rule, not a model.** What earns a line is in docs/report.md, and the same input giv
> L156: - **Use it anywhere** — CLI, JSON, web dashboard, or MCP for AI agents without giving them SSH (what an agent may 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `16d47c0c7c30` · [字段定义](../../DATASET.md)*
