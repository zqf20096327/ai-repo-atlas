# Twigpine/openclaude

⭐ 34,879 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Twigpine/openclaude) · [官网](https://openclaude.twigpine.com) · 组织维护

**统一接入云端与本地多种 LLM 的开源编码代理 CLI**

面向开发者的终端编码代理 CLI：以单一终端工作流（提示、工具、agents、MCP、斜杠命令、流式输出）接入多种云端与本地模型后端。提供 /provider 引导式配置与配置档案保存、bash/文件/grep/glob 工具、会话恢复与分叉（--resume/--continue/--fork-session）、后台会话管理（--bg/ps/logs/wait/kill/attach）与背景搜索模型深度检索会话记录。需 Node.js >=24.22.1；不读取 .claude 目录或 CLAUDE_CONFIG_DIR，配置独立存放于 ~/.openclaude。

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

- 一个 CLI 覆盖云端 API 与本地模型后端（OpenAI 兼容 API、Gemini、Ollama 等）
- 编码代理工具集：bash、文件工具、grep、glob、agents、tasks、MCP、web 工具
- 会话恢复/分叉与后台会话调度（--bg、ps、logs、wait、agents 命令）
- 自带 VS Code 扩展用于启动集成与主题支持

## 适用场景

- 在终端用同一套工作流切换多家云 API 和本地模型写代码
- 用后台会话跑长任务并在 CI 中等待其终态
- 按会话检索和分叉历史对话

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: OpenClaude is an open-source coding-agent CLI for cloud and local model providers.
> L9: Use OpenAI-compatible APIs, Gemini, GitHub Models, Codex OAuth, Codex, Ollama, Atomic Chat, and other supported back
> L101: - One CLI across cloud APIs and local model backends — no per-provider tooling

## 星数曲线

```mermaid
xychart-beta
    title "Twigpine/openclaude 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 34504 --> 34913
    line [34538, 34550, 34561, 34568, 34590, 34607, 34627, 34652, 34658, 34666, 34672, 34683, 34702, 34722, 34743, 34767, 34778, 34802, 34809, 34821, 34830, 34837, 34850, 34857, 34868, 34877, 34879]
```

2026-11-26 34,538 → 2026-12-25 34,879（+341）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ae02e9c494cf` · [字段定义](../../DATASET.md)*
