# juyterman1000/entroly

⭐ 495 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/juyterman1000/entroly) · [官网](https://juyterman1000.github.io/entroly/docs/index.html) · 个人维护

**面向编码 Agent 与 LLM 应用的本地上下文压缩与核验层**

Entroly 为 AI 编码代理和 LLM 应用提供令牌效率工具：在令牌预算内选择证据片段，生成 Context Receipts 记录保留与省略内容及原因，并从本地内容寻址存储恢复被省略的原始字节；WITNESS 可标记无来源支撑的声明，entroly-work resume 可从仓库证据重建另一代理未完成的工作。通过代理拦截 API 流量或编辑器 prompt hook 运行，不改代码、可保留现有模型与代理配置。提供 pip/npm/brew/docker 等多种安装路径，Apache-2.0 许可。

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

- 令牌预算内的上下文选择与可恢复压缩（receipt 记录省略原因）
- 本地内容寻址存储逐字节恢复被省略源码
- WITNESS 声明核验与 entroly-work 跨代理工作恢复
- 本地代理拦截 API 流量并导出 OpenTelemetry 用量/成本指标

## 适用场景

- 长会话逼近上下文上限时自动压缩工具输出并保留前缀缓存
- 核验代理回答是否有源码依据，标记无支撑声明
- 切换编码代理后从仓库证据恢复未完成任务
- 检查代理请求的输入/输出/缓存令牌与成本

## 场景标签

`Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L44:  Open source. Works through VS Code, Claude Code, Cursor, Codex, OpenClaw, GitHub Copilot, Aider, and OpenAI/Anthro
> L65: Entroly provides token-efficiency tooling for AI coding agents and LLM apps.
> L87: tools that an agent may skip; API traffic is intercepted only when it is routed

## 星数曲线

```mermaid
xychart-beta
    title "juyterman1000/entroly 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 487 --> 497
    line [488, 489, 491, 492, 493, 495, 496, 495, 495]
```

2026-11-20 488 → 2026-12-19 495（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8521a5716c87` · [字段定义](../../DATASET.md)*
