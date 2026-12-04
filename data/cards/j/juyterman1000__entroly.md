# juyterman1000/entroly

⭐ 491 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/juyterman1000/entroly) · [官网](https://juyterman1000.github.io/entroly/docs/index.html) · 个人维护 · 中文 README

**给编码 agent 与 LLM 应用做本地上下文预算与核验的效率层**

Entroly 是面向 AI 编码 agent 与 LLM 应用的本地优先工具：在 token 预算内选择上下文证据，生成 receipt 记录保留与省略内容及原因，并可从本地内容寻址存储恢复被省略的原始源码片段；提供 WITNESS 检查回答是否有源支撑、entroly-work resume 跨 agent 续接未完成任务，以及本地代理拦截 API 请求以查看用量与缓存计数。通过 MCP、编辑器 prompt hook 或代理接入既有 agent，不需要改代码，本地验证无需 API key；answer 质量评估不在此范围内。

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

- token 预算内的上下文选择与 receipt 记录，省略片段可从本地存储精确恢复
- WITNESS 标记无源支撑的声明，verify-claims 与 simulate 本地运行无需 API key
- entroly-work resume 从仓库证据重构被中断的任务，供接手 agent 确认
- 本地代理与 OpenTelemetry 桥导出 provider token/cache 计数与目录计价成本

## 适用场景

- 上下文接近上限的长 agent 会话需要压缩且保留可恢复证据
- 跨多个编码 agent 切换时恢复未完成的工作状态
- 在不改代码的前提下让既有编辑器插件和代理路由经过本地上下文优化
- 核对 AI 输出的每个声明是否有仓库源码支撑

## 场景标签

`Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L38:  Open source. Works through VS Code, Claude Code, Cursor, Codex, OpenClaw, GitHub Copilot, Aider, and OpenAI/Anthro
> L59: Entroly provides context assurance and token-efficiency tooling for AI coding
> L185: |**"I have an API key and my own app."** *(proxy user)*|`entroly proxy` → point `ANTHROPIC_BASE_URL` / `OPENAI_BAS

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7b79e25c31fe` · [字段定义](../../DATASET.md)*
