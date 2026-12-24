# microsoft/mcp-interviewer

⭐ 159 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/microsoft/mcp-interviewer) · 组织维护

**MCP server 问题检测 CLI：在 agent 接入前完成审查**

面向 MCP server 开发者的 Python CLI 审查工具：静态检查 MCP 规范违规、工具投毒/提示注入模式、上下文预算膨胀及对 OpenAI/Anthropic/Gemini 各自工具数量与命名限制的兼容性；可选 `--test` 用自适应多轮 LLM runner 做功能测试，并可调用指定 LLM 生成结构化评测（实验性）。输出 Markdown 报告、JSON 记分卡、可选 SARIF（对接 GitHub Code Scanning），支持 `diff` 对比两次结果。安装方式为 pip/uv；官方建议将被测 server 运行在容器内隔离，README 声明该项目为研究实验性质。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 11 类约束检查：MCP 规范、OpenAI/Anthropic/Gemini 兼容限制、安全 lint、schema 扁平度
- 可选多轮 LLM 功能测试，尊重 ToolAnnotations 安全提示（跳过 destructive 工具）
- 输出 Markdown/JSON/SARIF 报告，支持 GitHub Code Scanning 与记分卡 diff
- 默认走 OpenAI Chat Completions API，可自定客户端或指向本地 Ollama 端点

## 适用场景

- 发布 MCP server 前检查工具命名/数量是否超出各家模型限制
- CI 中扫描第三方 MCP server 的工具投毒与提示注入模式
- 用 LLM 功能测试验证 server 工具实际可被调用并符合声明的 outputSchema

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A Python CLI tool that helps you catch MCP server issues before your agents do.
> L13: The MCP Interviewer helps catch MCP specification issues, tool-poisoning / prompt-injection patterns, context-budge
> L35: MCP servers are intended to be used by LLM agents, so the interviewer can optionally test them with an adaptive mul

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/mcp-interviewer 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-24"]
    y-axis "stars" 157 --> 160
    line [158, 159, 159]
```

2026-11-25 158 → 2026-12-24 159（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `ce6152c58e52` · [字段定义](../../DATASET.md)*
