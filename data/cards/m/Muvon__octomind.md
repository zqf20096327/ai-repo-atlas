# Muvon/octomind

⭐ 660 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 个人维护

**给开发者的开源编码 agent 运行时：TOML 策略驱动自治执行**

Rust 编写的开源编码 agent harness，通过 MCP 给任意 LLM 提供读写文件、运行 shell、搜索代码、委派子 agent 等工具，以交互 CLI、stdin 管道、守护进程、WebSocket 或 ACP 五种形态运行。核心机制是把审批策略写成 TOML guardrails（guards/hooks/validators），配合随行运行的闭源组件 Besydr 做规划、完成度检查与经验沉淀，支持上下文压缩与会话内 recall。Octomind 本体 Apache 2.0，Besydr 闭源但目前免费随附。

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

- 一个 Rust 二进制覆盖 CLI/stdin/daemon/WebSocket/ACP 五种运行面
- TOML guardrails 确定性 guards/hooks/validators，适配 CI 与无人值守运行
- 任意模型来源：云服务或自带 key（OpenRouter/OpenAI/Anthropic/DeepSeek/Ollama 等）
- 支持标准 SKILL.md 技能、打包 agent tap 与按角色选模型、设花费上限

## 适用场景

- 在 CI 或定时任务中无人值守运行代码修改与修复
- 在编辑器（Zed/JetBrains/VS Code/Neovim）里接入 ACP agent
- 为同一仓库维护可复用、可发布的打包 agent 与技能
- 用确定性规则替代逐步人工审批来约束 agent 行为

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Octomind is an open-source coding agent harness. It gives any LLM the tools to work in a repository — read and edit
> L31: Besydr is the core and the heart of Octomind: the part that plans the work, checks it and learns from it. It is a s

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 130 --> 712
    line [230, 178, 619, 644, 651, 657, 661, 663, 662, 664, 637, 644, 645, 647, 654, 656, 657, 659, 657, 660, 658, 660]
```

2026-11-02 230 → 2026-12-05 660（+430）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1b478757d4ec` · [字段定义](../../DATASET.md)*
