# woai3c/x-code-cli

⭐ 50 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/woai3c/x-code-cli) · 个人维护

**模型无关的编码 agent CLI：复用 Claude Code 扩展生态**

一个开源命令行编码 agent，支持通过 `/model` 切换或连接任意 OpenAI 兼容端点来接入多家模型；插件加载器同时识别 `.x-code-plugin/` 与 `.claude-plugin/` 格式，可复用为 Claude Code 构建的插件、技能、子代理、MCP 服务器与 hooks。运行时覆盖规划、执行、记忆、上下文压缩与任务验证，提供 3 级权限模型、`/goal` 执行-验证-修复循环、本地 whisper.cpp 音频转录与 PDF 处理。需 Node.js >= 22，凭 ChatGPT 登录或各提供商 API key 使用。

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

- 多模型接入：内置 Anthropic/OpenAI/DeepSeek/Qwen/Gemini/xAI/GLM/Kimi 目录，并可接任意 OpenAI 兼容端点
- 兼容 Claude Code 插件/技能/子代理/MCP/hooks 格式
- 4 个内置子代理、Plan 模式与 /goal 执行-验证-修复循环
- 本地 whisper.cpp 音频转录与本地 PDF 处理，附件原文不上传

## 适用场景

- 在终端中用自然语言让 agent 规划并执行代码修改
- 复用已有的 Claude Code 插件与技能而无需迁移
- 按预算在不同模型提供商之间切换编码工作流
- 本地转录会议/语音附件并让模型基于文本处理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A model-agnostic coding agent CLI with Claude Code-compatible extensions.**
> L14: **Model agnostic** — Switch providers at any time with `/model`, or connect any OpenAI-compatible endpoint. One wor
> L16: **Claude Code-compatible extensions** — Reuse plugins, skills, sub-agents, MCP servers, and hooks built for Claude 

## 星数曲线

```mermaid
xychart-beta
    title "woai3c/x-code-cli 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-11-22 50 → 2026-12-21 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ec02fc601e22` · [字段定义](../../DATASET.md)*
