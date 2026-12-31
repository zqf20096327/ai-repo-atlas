# BajKasum/PromptPrinter

⭐ 10 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/BajKasum/PromptPrinter) · [官网](https://promptprinter.app) · 个人维护

**给开发者把粗想法加工成一条完整提示词的工具**

通过交互式提问补齐提示词要素的工具：用户描述需求后，内置角色 Finn 提出一个汇总问题，再生成可直接复制到任意 AI 的提示词，无法推断的信息以可见空档标注而非编造。提供 Web 应用、CLI（npm 包，可 --local 连接本地 Ollama 或 OpenAI 兼容端点）与 MCP server 三种形态，支持自托管（Node 24、Docker、Supabase 栈）。曾为付费服务，2026 年 11 月起转为开源（MIT）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web、终端 CLI 与 MCP server 三种使用形态，可自托管
- CLI --local 模式直连 Ollama 或任意 OpenAI 兼容 API，无需账号
- 保存的提示词可导出为 JSON、curl/Python/JavaScript 调用或 .prompt.md 文件
- 项目记忆：分析本地文件或公开 GitHub 仓库后掌握框架与约定

## 适用场景

- 写提示词前让 AI 只问一个关键问题补齐需求
- 在 Claude Code 等 MCP 客户端中生成和管理提示词
- 自托管一个用自己模型跑的提示词工作台

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Open-source tool for your AI workflow: a web app, a terminal CLI and an MCP server. Self-host it with your own model
> L22: PromptPrinter adds one step before that. You tell Finn, the dolphin, what you need. Finn asks **one** bundled
> L59: **Inside your AI client (MCP).** `promptprinter mcp` is an MCP server over stdio: it writes prompts and reads the

## 星数曲线

```mermaid
xychart-beta
    title "BajKasum/PromptPrinter 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `402d3b382ee4` · [字段定义](../../DATASET.md)*
