# Muvon/octomind

⭐ 669 · Rust · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 个人维护

**面向开发者的开源编码 agent 运行时：终端/CI/守护进程运行**

以单个 Rust 二进制提供的开源编码 agent harness：通过 MCP 给任意 LLM 提供读写文件、运行 shell、搜索代码、委派子 agent 等工具，同一二进制可作交互 CLI、stdin 管道、守护进程、WebSocket 服务器或编辑器内 ACP agent 运行。策略以 TOML guardrails 实现（调用前 guards、结果后 hooks、回合后 validators），支持从 tap 拉取打包 agent、自适应压缩保留长任务上下文。核心规划组件 Besydr 为闭源程序、随 Octomind 免费提供，可通过配置禁用以运行纯 agent 循环。安装方式为 curl/PowerShell 脚本或 Homebrew。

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

- 同一 Rust 二进制支持 CLI、stdin、daemon、WebSocket、ACP 五种运行面
- TOML 声明式 guardrails：guards/hooks/validators 三层确定性策略
- 通过 MCP 接入工具，支持从 tap 拉取打包 agent 与自定义 SKILL.md 技能
- 适配压缩与 recall 工具保留会话历史，支持按请求/会话设预算上限

## 适用场景

- 在 CI 或定时任务中无人值守运行编码 agent
- 在终端/SSH/tmux 中让 agent 读取代码并自行修复 bug
- 用 TOML 规则替代逐步人工审批控制 agent 行为
- 按角色选不同模型并控制 token 与成本开销

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Octomind gives any LLM the tools to work in a repository — read and edit files, run shells, search code, delegate t
> L64: - **Any model, any budget.** Use Octomind Cloud or your own key (OpenRouter, Anthropic, OpenAI, DeepSeek, Ollama, a

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 21 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13"]
    y-axis "stars" 634 --> 672
    line [661, 663, 662, 664, 637, 644, 645, 647, 654, 656, 657, 659, 657, 660, 658, 660, 663, 662, 666, 669, 669]
```

2026-11-14 661 → 2026-12-13 669（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `9e151886eee8` · [字段定义](../../DATASET.md)*
