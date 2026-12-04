# juyterman1000/entroly

⭐ 491 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/juyterman1000/entroly) · [官网](https://juyterman1000.github.io/entroly/docs/index.html) · 个人维护

**为编码 agent 和 LLM 应用做上下文预算、证据恢复与续接的工具层**

Entroly 提供面向 AI 编码 agent 与 LLM 应用的上下文管理与验证工具：在 token 预算内选择证据并生成 receipt 记录保留与省略内容，支持从内容寻址本地存储中恢复被省略的原始片段，用 WITNESS 标记无出处的回答，并在切换 agent 时从仓库证据重建未完成工作。本地运行，不强制 API key；通过 MCP、prompt hook、代理或 SDK 接入现有 agent 与模型配置。恢复能力有限制：对 JSON/日志/CSV 可恢复完整原文，对源码与散文仅返回省略部分。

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

- token 预算内的上下文选择，receipt 记录省略原因并可恢复原始字节
- WITNESS 对回答做来源核验，标记无支撑声明
- entroly-work resume 跨 agent 重建未完成任务状态
- 提供 SDK（compress/optimize）、MCP、prompt hook 与本地代理多种接入方式

## 适用场景

- 让编码 agent 在有限上下文预算内装入关键代码并保留可恢复凭证
- 核验 agent 回答中的声明是否有源码出处
- 在 Claude Code 与 Codex 等工具之间切换时恢复中断的工作
- 通过代理压缩长会话的工具输出以控制上下文用量

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L51: Entroly provides context assurance and token-efficiency tooling for AI coding
> L30:  Open source. Works through VS Code, Claude Code, Cursor, Codex, OpenClaw, GitHub Copilot, Aider, and OpenAI/Anthro
> L98: |🐍 **Python** (pip) — *recommended*|`pip install -U entroly`|Everything: the command-line tool, the server your AI 

## 星数曲线

```mermaid
xychart-beta
    title "juyterman1000/entroly 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-23", "2026-12-03", "2026-12-04"]
    y-axis "stars" 478 --> 492
    line [480, 483, 479, 483, 485, 486, 488, 489, 491, 491]
```

2026-11-01 480 → 2026-12-04 491（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `4b0ccdfa06d9` · [字段定义](../../DATASET.md)*
