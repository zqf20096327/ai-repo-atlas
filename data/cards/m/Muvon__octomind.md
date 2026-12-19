# Muvon/octomind

⭐ 673 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 组织维护

**给开发者的开源编码 agent 运行时：单二进制、任意模型、TOML 策略**

Rust 编写的单二进制 agent 运行时：通过 MCP 给 LLM 提供读写文件、运行 shell、搜索代码、委派子 agent 等工具；同一二进制可作为交互 CLI、stdin 管道、daemon、WebSocket 服务或编辑器中的 ACP agent 运行。安全策略以 TOML guardrails（前置守卫、后置钩子、回合校验器）形式落在仓库文件中，面向 CI/无人值守场景。闭源组件 Besydr 以插件形式参与规划、完成度检查与经验学习，可设 enabled=false 关闭。安装提供 shell/PowerShell 脚本与 Homebrew。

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

- 单二进制支持 CLI、stdin、daemon、WebSocket、ACP 多种运行形态
- TOML guardrails 提供前置守卫、后置钩子、回合校验器的确定性策略层
- 通过 MCP 接入文件读写、shell、搜索与子 agent 工具
- 支持 OpenRouter、OpenAI、Anthropic、DeepSeek、Ollama 等多个模型来源并可按角色配置

## 适用场景

- 在 CI 流水线中无人值守运行编码 agent
- 在终端或编辑器中让 agent 修复 bug 并重跑测试
- 用 TOML 策略文件替代逐步人工审批控制 agent 行为

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Open-source coding agent harness. One Rust binary, any model, every surface.
> L16: Octomind gives any LLM the tools to work in a repository — read and edit files, run shells, search code, delegate t

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 634 --> 678
    line [637, 644, 645, 647, 654, 656, 657, 659, 657, 660, 658, 660, 663, 662, 666, 669, 670, 669, 668, 673, 675]
```

2026-11-20 637 → 2026-12-19 675（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c33d363cfe3d` · [字段定义](../../DATASET.md)*
