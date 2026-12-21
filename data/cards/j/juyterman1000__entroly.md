# juyterman1000/entroly

⭐ 496 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/juyterman1000/entroly) · [官网](https://juyterman1000.github.io/entroly/docs/index.html) · 个人维护

**给编码 agent 与 LLM 应用做本地上下文预算、证据恢复与核对的效率层**

Entroly 以本地优先方式为 AI 编码 agent 与 LLM 应用提供 token 效率工具：Context Assurance 在 token 预算内选择证据，Context Receipts 记录保留/省略内容及原因，并可从内容寻址本地存储恢复被省略的原始字节；WITNESS 核对回答与源码，entroly-work resume 支持跨 agent 恢复未完成任务。通过 pip/npm/brew/Docker/Rust 源码构建分发，可经代理路由 API 流量或以 MCP、宿主 hook 集成，无需更换现有模型与 agent。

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

- Context Receipts 记录保留与省略原因，支持从本地存储逐字节恢复省略源码
- WITNESS 标记无来源支持的声明，配合精确恢复核对源保真度
- entroly-work resume 从仓库证据重建另一 agent 未完成的工作
- 本地代理压缩超长会话，前缀字节稳定以保留 provider 缓存

## 适用场景

- 编码上下文超出预算时选择并恢复被省略的代码片段
- 核对 agent 回答是否有源码依据
- 任务中途切换编码 agent 并恢复工作状态
- 经本地代理检查 provider 用量与账单构成

## 场景标签

`Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L44:  Open source. Works through VS Code, Claude Code, Cursor, Codex, OpenClaw, GitHub Copilot, Aider, and OpenAI/Anthro
> L65: Entroly provides token-efficiency tooling for AI coding agents and LLM apps.
> L191: |**"I have an API key and my own app."** *(proxy user)*|`entroly proxy` → point `ANTHROPIC_BASE_URL` / `OPENAI_BAS

## 星数曲线

```mermaid
xychart-beta
    title "juyterman1000/entroly 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 487 --> 497
    line [488, 489, 491, 492, 493, 495, 496, 495, 496]
```

2026-11-22 488 → 2026-12-21 496（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c90a3692d17d` · [字段定义](../../DATASET.md)*
