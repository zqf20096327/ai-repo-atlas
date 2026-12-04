# Muvon/octomind

⭐ 658 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 个人维护

**开源终端编码 Agent 运行时：单一二进制接入任意模型**

以 Rust 单二进制发布的编码 agent harness：为任意 LLM 提供读写文件、运行 shell、搜索代码、委派子 agent 等 MCP 工具，并可运行为交互 CLI、stdin 管道、daemon、WebSocket 服务或编辑器内的 ACP agent。策略以 TOML guardrails 声明（guards/hooks/validators），支持从 tap 安装打包 agent、会话压缩与技能系统。核心组件 Besydr 为闭源程序（当前随 Octomind 免费提供），负责规划、完成度检查与经验沉淀，可通过 enabled=false 关闭。支持 macOS/Linux/Windows 安装。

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

- 单一 Rust 二进制覆盖 CLI/stdin/daemon/WebSocket/ACP 五种运行面
- TOML guardrails 实现 guards、hooks、validators 的确定性策略执行
- MCP 客户端支持 stdio 与 Streamable HTTP 及 OAuth
- SKILL.md 技能按需激活，支持自定义 tap 发布 agent

## 适用场景

- 在 CI 或定时任务中无人值守运行编码 agent
- 在 Zed、JetBrains、VS Code、Neovim 等编辑器内接入 agent
- 为团队打包和分发带权限配置的专用 agent
- 按角色配置不同模型并限制每请求/每会话花费

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Octomind is an open-source coding agent harness. It gives any LLM the tools to work in a repository — read and edit
> L54: - **Any model, any budget.** Use Octomind Cloud or your own key (OpenRouter, Anthropic, OpenAI, DeepSeek, Ollama, a
> L168: |**MCP client**|stdio and Streamable HTTP servers, with OAuth; enable/disable servers mid-session|MCP tools|

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 23 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 130 --> 712
    line [199, 230, 178, 619, 644, 651, 657, 661, 663, 662, 664, 637, 644, 645, 647, 654, 656, 657, 659, 657, 660, 658, 658]
```

2026-11-01 199 → 2026-12-04 658（+459）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a1be3c21c4e9` · [字段定义](../../DATASET.md)*
