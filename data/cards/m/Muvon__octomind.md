# Muvon/octomind

⭐ 682 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 个人维护

**终端/CI/守护进程可跑的开源编码 agent 运行时，支持任意模型**

Octomind 是以单一二进制分发的开源编码 agent 及其运行时（Apache 2.0），在终端、CI 或守护进程中运行，可读取与编辑代码、执行命令、搜索仓库。核心机制：以 .agents/guardrails.toml 文件规则替代逐次工具审批，使无人值守运行可行；通过 SKILL.md 技能文件夹按需启动 MCP 服务器；长会话用压缩+recall 工具保持提示缓存有效；默认下载闭源免费插件 Besydr 负责规划、校验与经验学习，一行配置可关闭。支持按角色选择模型并设请求/会话花费上限。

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

- TOML 规则守卫（guards/hooks/validators）支持 CI、守护进程等无人值守场景
- MCP 原生工具与 SKILL.md 技能按需启动 MCP 服务器
- 会话压缩保留原文归档，recall 工具可逐字取回并维持提示缓存
- 支持 Octomind hub、自有 API key 或本地模型服务器三种模型来源

## 适用场景

- 在 CI 或定时任务中运行无人监督的代码修改 agent
- 用自己的模型 key 或本地模型服务跑编码 agent
- 为团队打包发布私有 agent 角色（如 reviewer）到私有 tap

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  Octomind — open-source coding agent harness
> L5:  An open-source coding agent for your terminal. Use it with the model you choose.
> L26: Octomind reads and edits your code, runs commands and searches your repository. It works with OpenAI, Anthropic, Op

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 20 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 655 --> 684
    line [657, 660, 658, 660, 663, 662, 666, 669, 670, 669, 668, 673, 675, 673, 676, 677, 679, 681, 682, 682]
```

2026-11-30 657 → 2026-12-29 682（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `8904b4b55da0` · [字段定义](../../DATASET.md)*
