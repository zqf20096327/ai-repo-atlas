# Muvon/octomind

⭐ 669 · Rust · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 组织维护

**开源 AI 编码 agent 运行时：单二进制接入任意模型，终端/CI/守护进程运行**

Octomind 是一个 Rust 单二进制的编码 agent harness：为任意 LLM 提供读写文件、运行 shell、搜索代码、委派子 agent 等 MCP 工具，同一二进制可作为交互 CLI、stdin 管道、daemon、WebSocket 服务器或编辑器内 ACP agent 运行。策略以 .agents/guardrails.toml 中的确定性 guards/hooks/validators 表达，用于无人工监督的 CI 与自主循环；支持从 tap 拉取打包 agent、会话压缩与基于 Besydr（闭源随附组件）的经验学习。安装提供脚本、Homebrew、crates.io 等途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制支持 CLI、stdin、daemon、WebSocket、ACP 五种运行形态
- TOML guardrails 实现无审批弹窗的策略即代码（pre-call guards / hooks / validators）
- 通过 OpenRouter、Anthropic、OpenAI、DeepSeek、Ollama 等接入任意模型，可按角色选模型并设预算上限
- 从 tap 拉取打包 agent（prompt、模型、MCP 服务器、工具权限），一个 TOML 文件即一个 agent

## 适用场景

- 在 CI 或定时任务中无人值守运行代码修改与修复
- 在终端/SSH/tmux 中用编码 agent 读写仓库并执行命令
- 在编辑器中通过 ACP 接入 agent
- 用 TOML 拦截危险命令并自动化 lint/format 修复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Open-source coding agent harness. One Rust binary, any model, every surface.
> L16: Octomind gives any LLM the tools to work in a repository — read and edit files, run shells, search code, delegate t

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 634 --> 672
    line [657, 661, 663, 662, 664, 637, 644, 645, 647, 654, 656, 657, 659, 657, 660, 658, 660, 663, 662, 666, 669, 669]
```

2026-11-13 657 → 2026-12-12 669（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7af103bf20e3` · [字段定义](../../DATASET.md)*
