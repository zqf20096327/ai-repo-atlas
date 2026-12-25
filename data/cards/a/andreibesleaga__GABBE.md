# andreibesleaga/GABBE

⭐ 24 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/andreibesleaga/GABBE) · [官网](https://andreibesleaga.github.io/GABBE/) · 个人维护

**把 AI 编码代理转化为受治理的软件工程团队的开发工具包**

面向软件开发流程的 Agentic 工程套件：将现有 AI 编码代理（Claude Code、Cursor、Copilot 等 16 种工具）配置为遵循 S00–S13 生命周期、规格驱动与质量门禁的工程团队。包含 231 个技能、107 个模板、95 个指南、37 个角色与 66 个 MCP 服务器配置；Loki Mode 提供多代理协作，Brain Mode（实验性）做元认知编排并在本地/远程模型间路由。通过 npx/pipx/脚本安装，按各工具格式生成技能文件。预算、策略规则、工具网关与回放为实验性功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 231 Skills、107 Templates、95 Guides、37 Personas 与 66 MCP 服务器配置
- S00–S13 全生命周期门禁，含六个人工审批节点
- Loki Mode 37 角色多代理协作与 Brain Mode 元认知编排
- OpenTelemetry GenAI 规范的决策与成本追踪

## 适用场景

- 为现有 AI 编码代理接入规格驱动与质量门禁流程
- 在 Claude Code、Cursor 等工具间共享同一套技能配置
- 大型项目中运行多代理分工协作
- 对 AI 输出做 evals 与安全护栏对齐 OWASP/NIST 框架

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: **GABBE turns the AI coding agent you already use into a governed software engineering team.**
> L19: - **One kit for every agent.** Claude Code, Cursor, Windsurf, GitHub Copilot / VS Code, Gemini,
> L43: - **Installs in one command.** `npx gabbe-kit init` (no Python needed) or

## 星数曲线

```mermaid
xychart-beta
    title "andreibesleaga/GABBE 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-25"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-26 23 → 2026-12-25 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `009603216417` · [字段定义](../../DATASET.md)*
