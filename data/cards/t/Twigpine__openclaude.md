# Twigpine/openclaude

⭐ 34,778 · TypeScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/Twigpine/openclaude) · [官网](https://openclaude.twigpine.com) · 组织维护

**面向开发者的多后端编码代理 CLI，统一终端工作流**

OpenClaude 是一个开源编码代理命令行工具，可接入云 API 与本地模型后端（OpenAI 兼容 API、Gemini、GitHub Models、Codex OAuth、Ollama 等），提供提示、工具调用、agents、MCP、slash 命令与流式输出。功能包括 `/provider` 引导式后端配置与 profile 保存、会话恢复/分叉/深度搜索、后台会话（`--bg`、`ps`、`wait`、`logs`、`attach`、`agents`）、print 模式后台 shell 超时控制，并附带 VS Code 扩展。运行需 Node.js >=24.22.1；配置独立存储于 `~/.openclaude`，不读取 `.claude` 目录，无需安装 Claude Code。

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

- 一个 CLI 覆盖云 API 与本地模型后端（Ollama、OpenAI 兼容、Gemini 等）
- 后台会话管理：ps/wait/logs/attach/agents 子命令与 JSON 结果输出
- 会话恢复、分叉与基于后台模型的会话内容深度搜索
- 自带 VS Code 扩展，MCP、slash 命令与工具集成

## 适用场景

- 在终端用统一的编码代理工作流切换不同模型后端
- 在后台运行长任务代理会话并在 CI 中等待其结束
- 接入本地模型（如 Ollama）进行离线编码代理工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: OpenClaude is an open-source coding-agent CLI for cloud and local model providers.
> L9: Use OpenAI-compatible APIs, Gemini, GitHub Models, Codex OAuth, Codex, Ollama, Atomic Chat, and other supported back
> L103: - Coding-agent workflows in one place: bash, file tools, grep, glob, agents, tasks, MCP, and web tools

## 星数曲线

```mermaid
xychart-beta
    title "Twigpine/openclaude 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 34360 --> 34816
    line [34398, 34405, 34420, 34425, 34452, 34475, 34485, 34500, 34538, 34550, 34561, 34568, 34590, 34607, 34627, 34652, 34658, 34666, 34672, 34683, 34702, 34722, 34743, 34767, 34778]
```

2026-11-16 34,398 → 2026-12-15 34,778（+380）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `f0cd9aaad758` · [字段定义](../../DATASET.md)*
