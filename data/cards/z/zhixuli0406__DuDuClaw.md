# zhixuli0406/DuDuClaw

⭐ 52 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/zhixuli0406/DuDuClaw) · [官网](https://duduclaw.dudustudio.monster/) · 组织维护 · 中文 README

**把 AI 编码 CLI 变成 11 个聊天应用里的 AI 员工**

以单个 Rust 二进制运行的网关层：将 Claude Code、Codex 等 10 个 CLI 后端接入 Telegram、LINE、Discord、Slack、飞书、钉钉等 11 个消息渠道，通过 MCP（JSON-RPC 2.0）桥接 AI 运行时与本地能力。内置 253 个 MCP 工具、SQLite 时序记忆与分层 wiki、4 种多账号轮换策略、策略内核与 OS 沙箱护栏、成本日志及 Web 仪表盘；独立 judge 审查每个结果，配置与记忆留在本机。可作独立 MCP memory server 运行，Apache 2.0，支持桌面应用、npm、源码构建与整机镜像多种形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 11 个消息渠道 + 11 个运行时 ID，后端可切换且上下文保留
- 253 个 MCP 工具（渠道/记忆/任务板/Odoo ERP/computer use），stdio 与 HTTP/SSE 传输
- 统一 LLM API 层覆盖 4 种原生协议与 8 个 OpenAI-compat 预设，跨供应商故障转移
- 独立 judge 审查结果、每笔成本记录，另有 Yocto 整机镜像 DuDuClaw OS

## 适用场景

- 让 AI 员工值守 LINE 公众号或团队 Discord/Slack
- 多个不同岗位的 agent 分配定时或重复任务
- 在本地部署记忆与配置不出机器的自托管 agent 平台
- 作为独立 MCP memory server 对外提供记忆服务

## 场景标签

`编码 Agent` `聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: All you need is one Rust binary. Channel routing, conversation memory, multi-account rotation, behavioral guardrails
> L47: The AI runtime is the brain, DuDuClaw is the plumbing, and MCP (JSON-RPC 2.0) is the bridge. Swap the brain, keep t
> L52: DuDuClaw (plumbing)

## 星数曲线

```mermaid
xychart-beta
    title "zhixuli0406/DuDuClaw 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-06", "2026-12-19", "2026-12-26"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 52, 52]
```

2026-11-27 51 → 2026-12-26 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `48db144546c8` · [字段定义](../../DATASET.md)*
