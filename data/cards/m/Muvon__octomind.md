# Muvon/octomind

⭐ 681 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 个人维护

**开源终端 AI 编码代理运行时：单二进制、任意模型、MCP 原生**

以单个二进制发布的编码代理：读取与编辑代码、执行命令、搜索仓库，可在终端、CI 或守护进程方式运行。核心机制包括基于 TOML 文件的 guardrails 规则替代逐次工具调用审批、会话压缩与 recall 工具回取原文、SKILL.md 技能按需启动 MCP 服务器、从 tap 拉取打包 agent。模型来源支持 Octomind hub 或自备 API key，可按角色选模型并设置每请求/每会话花费上限。默认安装附带闭源免费插件 Besydr，可通过配置关闭。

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

- TOML guardrails 规则替代审批提示，支持无人值守的 CI/守护进程运行
- MCP 原生工具体系，技能目录按需启动自己的 MCP 服务器
- 会话压缩保留档案原文，recall 工具可逐字回取任意片段
- 支持 Octomind hub、云厂商与本地模型服务器三种模型来源

## 适用场景

- 在 CI 流水线中无人值守运行自动化修复任务
- 在终端用自选模型（含本地 Ollama 服务器）进行代码修改
- 通过 tap 发布团队私有 agent 变体（如 acme:reviewer）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  Octomind — open-source coding agent harness
> L5:  An open-source coding agent for your terminal. Use it with the model you choose.
> L26: Octomind reads and edits your code, runs commands and searches your repository. It works with OpenAI, Anthropic, Op

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 655 --> 683
    line [659, 657, 660, 658, 660, 663, 662, 666, 669, 670, 669, 668, 673, 675, 673, 676, 677, 679, 681]
```

2026-11-28 659 → 2026-12-27 681（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `df8474fbcf6b` · [字段定义](../../DATASET.md)*
