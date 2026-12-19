# Twigpine/openclaude

⭐ 34,830 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/Twigpine/openclaude) · [官网](https://openclaude.twigpine.com) · 组织维护

**接任意 LLM 后端的开源终端编码 Agent CLI**

OpenClaude 是一个开源的编码 Agent 命令行工具，面向使用云端或本地模型的开发者。它把提示词、bash/文件工具、grep/glob、子 agent、任务、MCP、斜杠命令与流式输出整合进一个终端工作流；通过 /provider 引导配置并保存多个 provider 档案，凭据存于 .openclaude-profile.json，不自动加载 .env。支持会话恢复/分支（--resume/--fork-session）、后台会话（--bg/agents/logs/attach）、会话管理与基于后台模型的深度会话搜索；需 Node.js >=24.22.1，经 npm 全局安装，附 VS Code 扩展。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 3.3 天,年发版 45,160 位贡献者
- 涨星:近 1 天 **+33**(自 20261016 起算)
- 安装:npm 包 `@twigpine/openclaude` 月下载 1,322
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 一个 CLI 覆盖 OpenAI 兼容 API、Gemini、Ollama 等多种云端与本地后端
- 内置编码工作流：bash、文件工具、grep/glob、agents、MCP、斜杠命令
- 后台会话管理：--bg 派发、ps/logs/kill/wait、--fork-session 会话分支
- 捆绑 VS Code 扩展，AUR 社区包可用

## 适用场景

- 在终端里用不同云/本地模型运行编码 Agent 任务
- 后台派发长任务（如修测试、重构）并跟踪其状态与日志
- 用一条 CLI 管理会话历史并按内容深搜过往对话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: OpenClaude is an open-source coding-agent CLI for cloud and local model providers.
> L9: Use OpenAI-compatible APIs, Gemini, GitHub Models, Codex OAuth, Codex, Ollama, Atomic Chat, and other supported back
> L103: - Coding-agent workflows in one place: bash, file tools, grep, glob, agents, tasks, MCP, and web tools

## 星数曲线

```mermaid
xychart-beta
    title "Twigpine/openclaude 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 34385 --> 34870
    line [34425, 34452, 34475, 34485, 34500, 34538, 34550, 34561, 34568, 34590, 34607, 34627, 34652, 34658, 34666, 34672, 34683, 34702, 34722, 34743, 34767, 34778, 34802, 34809, 34821, 34830]
```

2026-11-20 34,425 → 2026-12-19 34,830（+405）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `003a3c427539` · [字段定义](../../DATASET.md)*
