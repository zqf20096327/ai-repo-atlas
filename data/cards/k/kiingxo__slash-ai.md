# kiingxo/slash-ai

⭐ 20 · Dart · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kiingxo/slash-ai) · [官网](https://useslash.dev/) · 个人维护

**从手机监控 Linux 服务器的 SSH 客户端，带需确认的 AI 运维代理**

Flutter + Rust 构建的移动端 Linux 服务器运维应用：通过 SSH 添加服务器后，提供每秒流式的 CPU/内存/网络指标、终端、容器与服务查看、日志 tail、磁盘占用、cron、SSH 隧道等功能。安全检查只读取并打分。AI 部分：Agent 支持 Ops（SSH 操作服务器）、Build（GitHub 仓库）、Ask 三种模式，读操作直接执行、变更操作需用户确认；Sentinel 守护进程在服务器端按规则告警并可接入 Slack/Telegram 等通知渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每秒流式服务器指标、终端、日志、容器与 cron 管理
- Agent 三模式（Ops/Build/Ask），变更操作需用户确认后执行
- Sentinel 服务器端规则告警，支持 Slack/Teams/Telegram/ntfy 等通知
- slashd 为 Rust 程序，经 SSH 通信、不开端口，并提供只读 MCP server

## 适用场景

- 在手机上查看多台 Linux 服务器的实时负载与进程
- 让 Agent 排查某台服务器变慢的原因
- 服务器磁盘/证书/服务异常时通过 IM 渠道收到告警

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Slash is an app for keeping an eye on your Linux servers from your phone.
> L45: **Ask the agent.** Type something like "why is web-1 slow?" or "check every server and fix what's wrong". In Ops mo

## 星数曲线

```mermaid
xychart-beta
    title "kiingxo/slash-ai 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-25 20 → 2026-12-24 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bddd93443ec2` · [字段定义](../../DATASET.md)*
