# Muvon/octomind

⭐ 679 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 组织维护

**面向开发者的开源终端 AI 编码 agent 与运行时，任选模型**

Octomind 是一个可执行文件形式的编码 agent 运行时：读取与编辑代码、运行命令、搜索仓库，可在终端、CI 或 daemon 方式运行。通过规则文件替代逐次工具调用批准，使无人值守运行成为可能；支持 OpenAI、Anthropic、OpenRouter、DeepSeek、Ollama 等 provider，也支持本地模型服务（默认 localhost:11434）。模型、工具、角色、guardrails、预算均以 TOML 配置。默认安装附带闭源免费插件 Besydr（规划/校验/学习），一行配置可关闭。本体为 Apache 2.0。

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

- 单一二进制，MCP 原生，可在终端、CI、daemon 运行
- policy as code：guardrails/hooks/validators 写在 TOML 与脚本中
- 上下文压缩 + recall 工具逐字取回历史块，保留 prompt cache
- 打包 agent 从 tap 分发，`octomind run developer` 即取即用

## 适用场景

- 在 CI 中无人值守运行自动修复/重构任务
- 按角色与预算为每个任务选择不同模型
- 接入本地模型服务器离线跑编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  Octomind — open-source coding agent harness
> L26: Octomind reads and edits your code, runs commands and searches your repository. It works with OpenAI, Anthropic, Op
> L90: - **Any model, any budget.** Use Octomind Cloud or your own key (OpenRouter, Anthropic, OpenAI, DeepSeek, Ollama, a

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 652 --> 679
    line [654, 656, 657, 659, 657, 660, 658, 660, 663, 662, 666, 669, 670, 669, 668, 673, 675, 673, 676, 677]
```

2026-11-25 654 → 2026-12-24 677（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3eca59450576` · [字段定义](../../DATASET.md)*
