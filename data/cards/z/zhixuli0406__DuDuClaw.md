# zhixuli0406/DuDuClaw

⭐ 52 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/zhixuli0406/DuDuClaw) · [官网](https://duduclaw.dudustudio.monster/) · 组织维护 · 中文 README

**把 AI 编码 CLI 变成聊天应用里的 AI 员工的自托管网关**

DuDuClaw 是一个自托管的 Rust 网关，把 Claude Code、Codex 等 11 种 AI CLI 运行时接入 Telegram、LINE、Discord、Slack、飞书、钉钉等 11 个聊天渠道，每个 agent 配独立 bot token。内置 SQLite 时序记忆与分层 wiki、4 种多账号轮换与跨 provider 故障转移、253 个 MCP 工具、策略内核与 OS 沙箱、Web 仪表盘与任务板；独立 judge 在交付前审查产出，成本逐条记录。本体不含 LLM，需自备 CLI、OpenAI 兼容 API key 或本地推理服务；核心 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个聊天渠道与 11 种 CLI 运行时，后端可热切换且上下文保留
- 253 个 MCP 工具，stdio 与 HTTP/SSE 传输，外部客户端按 scope 授权
- SQLite 时序记忆 + 分层 wiki 自动注入，本地保存
- 4 种轮换策略与跨 provider failover，价格注册表与成本记录

## 适用场景

- 让 AI agent 驻守团队的 Telegram/LINE/Discord/飞书账号接活
- 多个不同岗位的 agent 共享同一套工具、记忆与权限体系
- 在本地或服务器上自托管 agent 网关并审计每笔开销
- 用 DuDuClaw OS 整机镜像把 agent 部署成一插即用设备

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L7: DuDuClaw turns AI command-line tools such as Claude Code and Codex into AI employees who actually deliver: they staf
> L50: AI Runtime (brain) — Claude Code / Codex / Grok / … (10 CLIs) / OpenAI-compat
> L155: |Multi-runtime|11 runtime ids: Claude Code / Codex / Grok / Qwen Code / Kimi Code / GitHub Copilot CLI / Kiro / Cu

## 星数曲线

```mermaid
xychart-beta
    title "zhixuli0406/DuDuClaw 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-06", "2026-12-19", "2026-12-22"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 52, 52]
```

2026-11-23 51 → 2026-12-22 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0b02f7878d64` · [字段定义](../../DATASET.md)*
