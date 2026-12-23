# woai3c/x-code-cli

⭐ 50 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/woai3c/x-code-cli) · 个人维护

**给开发者的模型无关编码 Agent 命令行工具**

开源编码 Agent CLI，支持在 Claude、GPT、Gemini、DeepSeek、Qwen、Kimi 或任意 OpenAI 兼容端点之间用 /model 切换，一套工作流运行任意模型。兼容 Claude Code 的插件、技能、子 Agent、MCP 服务器与 hooks 格式（.x-code-plugin/ 与 .claude-plugin/ 均可加载）。运行时覆盖规划、执行、记忆、上下文管理与任务验证，含 4 个内置子 Agent、/plan 计划模式、/goal 目标循环与三级权限模型。本地音频转录经 whisper.cpp 在隔离进程完成。声明为独立开源项目，与 Anthropic 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型无关：/model 切换或接入任意 OpenAI 兼容端点（custom:<model-id>）
- 兼容 Claude Code 插件、skills、子 Agent、MCP 与 hooks 格式
- 内置 explore/plan/worker/goal-verifier 四个子 Agent 与 /plan、/goal 循环
- 本地 Whisper 音频转录与 PDF 页级处理，原始字节不上传

## 适用场景

- 在多个模型服务商间切换而不改变编码 Agent 工作流
- 复用已有的 Claude Code 插件与技能
- 通过 /goal 让 Agent 循环执行-验证-修复直到通过
- 接入 vLLM、OpenRouter 或企业内部网关的自定义模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: **Model agnostic** — Switch providers at any time with `/model`, or connect any OpenAI-compatible endpoint. One wor
> L16: **Claude Code-compatible extensions** — Reuse plugins, skills, sub-agents, MCP servers, and hooks built for Claude 
> L20: **Complete agent runtime** — More than a chat wrapper: it covers planning, execution, memory, context management, a

## 星数曲线

```mermaid
xychart-beta
    title "woai3c/x-code-cli 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-11-24 50 → 2026-12-23 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f6342b466186` · [字段定义](../../DATASET.md)*
