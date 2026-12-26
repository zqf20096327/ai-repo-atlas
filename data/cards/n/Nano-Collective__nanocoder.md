# Nano-Collective/nanocoder

⭐ 2,621 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Nano-Collective/nanocoder) · [官网](https://docs.nanocollective.org/nanocoder) · 组织维护 · 中文 README

**终端内的开源编码 Agent：自带模型、代码留在本机**

由社区集体 Nano Collective 维护的终端编码 Agent，非公司产品。用户可自选模型运行 agentic coding：通过 Ollama 使用本地模型，或接入任何 OpenAI 兼容 API（如 OpenRouter、Requesty、Anthropic、Google）。提供 provider/model 命令行参数、非交互运行模式、review 与 PR worktree 等子命令、全屏与内联两种渲染模式、MCP 服务器与 Skills/hooks 等扩展机制。通过 npm、Homebrew 或 Nix Flakes 安装；review 子命令需交互式终端，输出暂不能重定向捕获。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 架构：Ollama 本地模型与 OpenAI 兼容 API 可选
- CLI 指定 provider/model 的非交互运行模式
- Fullscreen 与 Inline 两种终端渲染模式
- Skills、subagents、hooks、MCP 服务器等扩展机制

## 适用场景

- 在终端用自选模型进行 agentic 编码
- 用本地模型（Ollama）处理代码、数据不出本机
- 通过 worktree 子命令在隔离目录检视 PR

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Built by the Nano Collective, a community collective building AI tooling not for profit, but for the community. Nano
> L61: - **Configuration** - AI providers, MCP servers, preferences, logging, timeouts
> L62: - **Features** - Skills (commands, subagents, tools, event triggers), lifecycle hooks, the per-project daemon, chec

## 星数曲线

```mermaid
xychart-beta
    title "Nano-Collective/nanocoder 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2585 --> 2624
    line [2588, 2590, 2591, 2594, 2595, 2594, 2595, 2598, 2602, 2604, 2605, 2606, 2611, 2612, 2615, 2614, 2615, 2616, 2617, 2621, 2621]
```

2026-11-27 2,588 → 2026-12-26 2,621（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4ff19c21b788` · [字段定义](../../DATASET.md)*
