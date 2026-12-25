# Wolfe-Jam/grok-faf-mcp

⭐ 21 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Wolfe-Jam/grok-faf-mcp) · [官网](https://faf.one) · 个人维护

**为 xAI Grok 提供基于 URL 的持久项目上下文 MCP 服务器**

面向 xAI Grok 开发者的 MCP 服务器，托管于 Cloudflare Workers（mcpaas.live/grok/mcp/v1），也提供本地 stdio 部署。围绕 IANA 注册的 .faf（vnd.faf+yaml）格式，提供 12 个核心工具：faf_init 在项目根目录生成 project.faf，faf_score 给出 AI 就绪度评分，faf_sync 从 project.faf 写出 CLAUDE.md/AGENTS.md 等上下文文件，另有 refresh_faf、.fafm 记忆层刷新与编排推荐工具。服务器指令引导 Grok 先读 project.faf 再回答项目问题，减少每会话重复解释。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- URL 配置即接入的 MCP 服务器，托管端与 npm 包使用同一 always-33 评分内核（WASM）
- faf_init 仅在项目根目录生成 project.faf，并逐条列出建议供用户确认
- faf_sync 从 project.faf 单向写出 CLAUDE.md、AGENTS.md、.cursorrules 等上下文文件
- 提供 refresh_faf/.fafm 记忆层刷新与仅建议、不自动执行的编排工具

## 适用场景

- 让 Grok 每个会话都能读取持久化的项目栈、目标与命令上下文
- 为代码仓库生成并持续评分 project.faf 上下文清单
- 从单一 project.faf 同步生成多工具的上下文文件

## 场景标签

`Agent 记忆` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Persistent Project Context for xAI Grok.
> L113: |**WHAT** is it?|Persistent project context for xAI Grok — URL-first deployment, IANA-registered .faf format|
> L168: Tools:   12 core by default (bunx) — re-grounding (refresh_faf/fafm/blend), LAZY-RAG, orchestration substrate, FAF

## 星数曲线

```mermaid
xychart-beta
    title "Wolfe-Jam/grok-faf-mcp 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-26 19 → 2026-12-25 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e261eea2734a` · [字段定义](../../DATASET.md)*
