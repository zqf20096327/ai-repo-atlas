# yungSNAT/reformed-agent

⭐ 241 · Rust · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/yungSNAT/reformed-agent) · 个人维护

**无需 Python/Node 的 Rust 版 Hermes Agent 命令行自主代理运行时**

Hermes Agent 的 Rust 移植，以 Rust 二进制形式分发，提供命令行交互、一次性查询、网关模式（cron 任务、HTTP webhook、聊天平台）与 TUI 会话。支持按运行设置 --max-turns/--max-cost 上限、回退模型、单实例交互保护、诊断 bundle，以及从 Hermes、Claude Code、Codex 的配置迁移导入。安装方式包括预编译二进制（含 SHA256/cosign 签名校验）、deb/rpm 包、Homebrew、cargo 或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 二进制分发，安装无需 Python/Node.js 运行时
- 一次性查询支持 --max-turns 与 --max-cost 运行级上限
- hermes-ultra migrate/import-agent 从 Hermes、Claude Code、Codex 迁移配置
- 网关模式提供 cron 任务、HTTP webhook 与桌面端本地会话协议

## 适用场景

- 在无 Python/Node 环境的机器上运行 Hermes 风格的自主代理
- 给一次性代理任务设定回合数与成本上限并取回退出码
- 把现有 Hermes/Claude Code/Codex 配置迁移到统一代理主目录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Reformed Agent is a Rust port of Hermes Agent and a Rust-first autonomous agent runtime that you run from the comma
> L78: cargo install --git https://github.com/yungSNAT/reformed-agent hermes-cli --locked --bin hermes-agent-ultra --bin h

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 0 --> 264
    line [6, 7, 8, 241]
```

2026-11-25 6 → 2026-12-05 241（+235）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `2fbccb7c187f` · [字段定义](../../DATASET.md)*
