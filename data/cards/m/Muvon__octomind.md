# Muvon/octomind

⭐ 659 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 个人维护

**面向开发者的开源编码 agent 与运行时，单二进制多模型多形态运行**

Rust 编写的单二进制 coding agent harness：给任意 LLM 提供仓库内读写文件、运行 shell、搜索代码、委派子 agent 等 MCP 工具，并以交互 CLI、stdin 管道、daemon、WebSocket、ACP 五种形态运行。安全策略以 TOML guardrails 落盘（前置守卫/后置钩子/回合校验器），替代人工审批弹窗，使其可在 CI 与无人值守场景运行。模型可来自 Octomind hub 或自备 key，按角色选模型并可设预算上限；可选 Besydr 插件负责规划、完成度核查与经验沉淀。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制支持 CLI/stdin/daemon/WebSocket/ACP 五种运行形态
- TOML guardrails 实现确定性策略：guards、hooks、validators 三层
- 支持 OpenRouter/OpenAI/Anthropic/DeepSeek/Ollama 等自有 provider，按角色选模型并设花费上限
- tap 系统分发打包 agent（prompt、模型、MCP 服务器、工具权限），SKILL.md 技能按需加载

## 适用场景

- 在终端与代码仓库中运行编码 agent 修 bug、写功能
- 在 CI 或定时任务中无人值守运行 agent，用 guardrails 控制风险操作
- 在 Zed/JetBrains/VS Code/Neovim 等编辑器中以 ACP 方式内嵌 agent
- 自建团队 tap 发布私有角色 agent（如 reviewer）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Octomind is an open-source coding agent harness. It gives any LLM the tools to work in a repository — read and edit
> L40: - **Any model, any budget.** Use Octomind Cloud or your own key (OpenRouter, Anthropic, OpenAI, DeepSeek, Ollama, a

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 23 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 130 --> 712
    line [179, 182, 181, 199, 230, 178, 619, 644, 651, 657, 661, 663, 662, 664, 637, 644, 645, 647, 654, 656, 657, 659, 659]
```

2026-10-27 179 → 2026-11-29 659（+480）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `34eab76927ed` · [字段定义](../../DATASET.md)*
