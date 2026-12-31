# IMNMV/ClaudeR

⭐ 390 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/IMNMV/ClaudeR) · 个人维护

**让 LLM agent 通过 MCP 连接 RStudio 中的实时 R 会话**

ClaudeR 是一个 MCP 服务器，把 Claude Code、Codex 等 MCP 兼容 agent 连接到用户正在使用的 R/Python 会话（RStudio 或 Positron）：agent 在用户环境中直接运行代码、查看绘图、读取对象、编辑打开的文件。支持多 agent 共享或隔离会话、通过消息板协调，并内置 run_annotation_job 批量标注与手稿审计功能（p 值阈值核验等）。以 R 包加配套 Python 包形式分发，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 MCP agent 接入实时 R/Python 会话，agent 直接在用户环境中运行代码并查看绘图
- 多 agent 编排：共享或隔离会话，通过消息板与 wake_on_message 协调
- run_annotation_job 批量标注任务，支持空目录隔离调用与断点续跑
- 手稿审计：核验报告中的 p 值阈值（如 p < .001）等统计声明

## 适用场景

- 让 Claude Code 直接在我的 RStudio 数据会话里做交互式分析
- 多个 agent 分工处理不同数据集
- 批量标注数据并审计论文中的统计数字

## 场景标签

`多智能体` `编码 Agent` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Connect a live R or Python session, in RStudio or Positron, to Claude Code, Codex, or any MCP-based LLM agent. For 
> L17: **ClaudeR** connects MCP-configured LLM agents, like Claude Code or Codex, to the R session you are already working
> L15:  ClaudeR MCP server

## 星数曲线

```mermaid
xychart-beta
    title "IMNMV/ClaudeR 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 377 --> 391
    line [378, 380, 381, 382, 383, 386, 387, 388, 389, 390, 390]
```

2026-12-02 378 → 2026-12-31 390（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `51b1ccbfcd3f` · [字段定义](../../DATASET.md)*
