# Muvon/octomind

⭐ 681 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 个人维护

**终端/CI 用的开源编码 agent 运行时，任意模型、MCP 原生**

Octomind 是一个开源编码 agent 与 agent 运行时：读取并编辑代码、运行命令、搜索仓库，支持终端交互、CI 与守护进程运行。其机制包括基于 .agents/guardrails.toml 的规则式守卫（guards/hooks/validators，无需逐次人工批准）、AGENTS.md 与 SKILL.md 技能装配上下文、长会话压缩（可 recall 还原原文块）、通过 tap 分发打包 agent（如 developer）。默认随安装附带闭源免费插件 Besydr，负责规划、检查与经验学习，可一行配置关闭。安装覆盖 macOS/Linux/Windows，经安装脚本、Homebrew 或 Crates.io 获取。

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

- TOML 规则文件替代人工批准（guards/hooks/validators），适配无人值守 CI/守护进程运行
- 支持 OpenAI、Anthropic、OpenRouter、DeepSeek、Ollama 等模型来源，可按角色分配模型并设花费上限
- 长会话压缩与 recall 工具保持 prompt cache 有效，可逐字还原被压缩内容
- 以 tap 分发打包 agent（单个 TOML 文件定义），技能匹配加载并按需启动 MCP 服务器

## 适用场景

- 在终端里让 agent 直接修复 bug 并重跑测试
- 在 CI 或定时任务中无人值守运行编码 agent
- 用自有 API key 或本地模型服务器驱动编码流程并控制预算

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  Octomind — open-source coding agent harness
> L26: Octomind reads and edits your code, runs commands and searches your repository. It works with OpenAI, Anthropic, Op
> L67: Besydr plans the work, checks it and learns from it. It is a separate, closed-source program, and so far it is free

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 655 --> 681
    line [657, 659, 657, 660, 658, 660, 663, 662, 666, 669, 670, 669, 668, 673, 675, 673, 676, 677, 679, 679]
```

2026-11-27 657 → 2026-12-26 679（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d5cc3de718c3` · [字段定义](../../DATASET.md)*
