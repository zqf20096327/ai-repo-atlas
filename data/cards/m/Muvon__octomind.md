# Muvon/octomind

⭐ 662 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 个人维护

**给开发者的开源编码 Agent 运行时：一个二进制驱动模型操作代码库**

以单个 Rust 二进制发布的开源编码 agent harness（Apache 2.0），通过 MCP 为任意 LLM 提供读写文件、运行 shell、搜索代码、委派子 agent 等仓库操作工具。同一二进制可运行为交互式 CLI、stdin 管道、守护进程、WebSocket 服务或编辑器内 ACP agent。策略以 TOML guardrails 文件声明（pre-call guards、hooks、validators），支持 CI/无人值守运行；配套闭源组件 Besydr 负责规划、完成度检查与从会话中沉淀经验。支持 OpenRouter、OpenAI、Anthropic、DeepSeek、Ollama 等模型来源，可按角色选模型并设置预算上限。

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

- 一个 Rust 二进制覆盖 CLI/stdin/daemon/WebSocket/ACP 五种运行形态
- TOML 声明式 guardrails：guards、hooks、validators 三层确定性策略，适配 CI 无人值守
- 通过 MCP 提供文件读写、shell、代码搜索、子 agent 委派等工具
- 支持 SKILL.md 技能文件夹、agent 打包分发（tap registry）与按角色/会话的预算控制

## 适用场景

- 在 CI 或定时任务中无人值守运行编码 agent
- 在终端或编辑器中让 agent 自动修复 bug 并重跑测试
- 用 guardrails 脚本替代逐次人工审批
- 按项目沉淀经验教训供后续会话复用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Octomind gives any LLM the tools to work in a repository — read and edit files, run shells, search code, delegate t
> L41: Besydr is the core and the heart of Octomind: the part that plans the work, checks it and learns from it. It is a s
> L64: - **Any model, any budget.** Use Octomind Cloud or your own key (OpenRouter, Anthropic, OpenAI, DeepSeek, Ollama, a

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 130 --> 712
    line [178, 619, 644, 651, 657, 661, 663, 662, 664, 637, 644, 645, 647, 654, 656, 657, 659, 657, 660, 658, 660, 663, 662]
```

2026-11-07 178 → 2026-12-07 662（+484）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `30ec81e04855` · [字段定义](../../DATASET.md)*
