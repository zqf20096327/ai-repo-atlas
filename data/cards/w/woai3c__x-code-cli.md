# woai3c/x-code-cli

⭐ 51 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/woai3c/x-code-cli) · 个人维护 · 中文 README

**模型无关的编码 Agent CLI：多模型接入与扩展生态**

开源的命令行编码 Agent 运行时，覆盖规划、执行、记忆、上下文管理与任务验证。通过环境变量或 /model 切换接入多家模型服务商及任意 OpenAI 兼容端点；复用 Claude Code 的插件、技能、子代理、MCP 服务器与 hooks 格式（.x-code-plugin/ 与 .claude-plugin/ 均可识别）。内置 4 个子代理、plan 模式、goal 循环、会话分支与压缩、3 级权限模型。需 Node.js >= 22，通过 npm 全局安装；本地音频转录依赖 whisper.cpp，模型首次下载经 SHA-256 校验。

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

- 通过 /model 与环境变量接入多家模型及任意 OpenAI 兼容端点
- 复用 Claude Code 格式的插件、技能、子代理与 MCP hooks
- 内置 4 个子代理、plan 模式与 /goal 执行-验证-修复循环
- 本地 whisper.cpp 音频转录与本地 PDF/OCR 处理，原始字节不上传

## 适用场景

- 在终端中以对话方式让 Agent 解释、重构或修改代码
- 按成本或可用性随时切换模型服务商而不改变工作流
- 复用已有的 Claude Code 插件与技能资产
- 通过 MCP 与自定义命令扩展 Agent 工具集

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: **Model agnostic** — Switch providers at any time with `/model`, or connect any OpenAI-compatible endpoint. One wor
> L16: **Claude Code-compatible extensions** — Reuse plugins, skills, sub-agents, MCP servers, and hooks built for Claude 
> L20: **Complete agent runtime** — More than a chat wrapper: it covers planning, execution, memory, context management, a

## 星数曲线

```mermaid
xychart-beta
    title "woai3c/x-code-cli 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 49 --> 52
    line [50, 51, 51]
```

2026-11-27 50 → 2026-12-26 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `13957b4fd62c` · [字段定义](../../DATASET.md)*
