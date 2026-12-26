# juyterman1000/entroly

⭐ 497 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/juyterman1000/entroly) · [官网](https://juyterman1000.github.io/entroly/docs/index.html) · 个人维护 · 中文 README

**给编码 Agent 与 LLM 应用做上下文压缩与证据恢复的本地工具层**

Entroly 为 AI 编码 Agent 和 LLM 应用提供本地运行的上下文效率工具：在 token 预算内选择证据，Context Receipts 记录保留与省略的内容及原因，并可从内容寻址的本地存储恢复被省略的原始字节；WITNESS 检查回答中的无出处声明，entroly-work resume 可从仓库证据重建未完成工作以在不同 Agent 间接力。通过代理、MCP、编辑器插件或 Python SDK 接入，无需更改现有模型与 Agent 配置。本地校验无需 API key；恢复依赖本地存储与源字节仍可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- token 预算内的上下文选择与 Context Receipts 记录保留/省略原因
- 从内容寻址本地存储按字节精确恢复被省略的源代码片段
- WITNESS 对回答与源码比对，标记无出处的声明
- entroly-work resume 在多个编码 Agent 之间重建未完成任务

## 适用场景

- 长会话逼近上下文上限时压缩工具输出并保留可恢复证据
- 检查 Agent 回答是否缺少对应源码支撑
- 在不同编码 Agent 之间接续未完成的工作
- 通过本地代理观察并管理模型输入 token 成本

## 场景标签

`Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L44:  Open source. Works through VS Code, Claude Code, Cursor, Codex, OpenClaw, GitHub Copilot, Aider, and OpenAI/Anthro
> L65: Entroly provides token-efficiency tooling for AI coding agents and LLM apps.
> L125: |🐍 **Python** (pip) — *recommended*|`pip install -U entroly`|Everything: the command-line tool, the server your AI

## 星数曲线

```mermaid
xychart-beta
    title "juyterman1000/entroly 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 488 --> 498
    line [489, 491, 492, 493, 495, 496, 495, 496, 497, 497]
```

2026-11-27 489 → 2026-12-26 497（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `69c4b5c4878c` · [字段定义](../../DATASET.md)*
