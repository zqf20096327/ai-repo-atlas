# yungSNAT/reformed-agent

⭐ 298 · Rust · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/yungSNAT/reformed-agent) · 个人维护

**面向开发者的 Rust 版 Hermes Agent 运行时，无需 Python/Node**

Hermes Agent 的 Rust 移植版，作为命令行与聊天平台上的自主 agent 运行时，以预编译 Rust 二进制安装，不依赖 Python 或 Node.js 运行时，目标是与上游 hermes-agent 功能对等，并继承 Hermes Agent Ultra 的可靠性、安全与运维控制层。支持 gateway 模式服务 cron 任务与 HTTP webhook、一次性查询的单次回合/成本上限、从 Hermes Agent 主目录及 Claude Code/Codex 的配置迁移导入，提供 deb/rpm/Homebrew/源码等多种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 二进制安装，无需 Python 或 Node.js 运行时
- 一次性查询可按运行设置 --max-turns 与 --max-cost 上限
- gateway 模式服务 cron 任务、HTTP webhook 与 Hermes Desktop 本地模式
- 提供从 Hermes 主目录及 Claude Code/Codex 配置的迁移导入工具

## 适用场景

- 在无 Python/Node.js 环境的机器上运行 Hermes 类 agent
- 通过 migrate 命令将现有 Hermes Agent 配置迁入本运行时
- 限制单次 agent 运行的回合数与成本预算
- 以 gateway 方式运行定时任务与 webhook

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Reformed Agent is a Rust port of Hermes Agent and a Rust-first autonomous agent runtime that you run from the comma
> L144: Gateway mode, in the foreground. Without chat platforms the gateway serves only cron jobs and HTTP webhooks; `herm
> L174: ### Importing from Claude Code or Codex

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 327
    line [6, 7, 8, 241, 298]
```

2026-11-25 6 → 2026-12-06 298（+292）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `8f1c6aa74ff9` · [字段定义](../../DATASET.md)*
