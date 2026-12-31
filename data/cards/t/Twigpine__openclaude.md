# Twigpine/openclaude

⭐ 34,907 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Twigpine/openclaude) · [官网](https://openclaude.twigpine.com) · 组织维护

**面向开发者的多后端终端编码 Agent CLI**

OpenClaude 是开源的编码 Agent 命令行工具，统一接入云端 API 与本地模型后端，包括 OpenAI 兼容 API、Gemini、GitHub Models、Codex OAuth、Ollama、Atomic Chat 等。工作流涵盖提示、工具调用、子 Agent、MCP、斜杠命令与流式输出，内置 bash、文件工具、grep/glob、任务与 Web 搜索（默认 Exa）。通过 /provider 引导式配置并保存凭证档案，支持会话恢复/分叉、后台会话（--bg/ps/wait/logs/kill）与 headless 打印模式。运行需 Node.js >=24.22.1，npm 全局安装或 AUR 包安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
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

- 一个 CLI 覆盖云端 API 与本地模型后端，/provider 引导配置并保存档案
- 编码 Agent 工作流集成 bash、文件工具、grep/glob、Agent、任务、MCP 与 Web 工具
- 后台会话管理：--bg 运行、ps/wait/logs/kill 与退出码约定
- 附带的 VS Code 扩展提供启动集成与主题支持

## 适用场景

- 在终端里用统一的编码 Agent 流程接不同模型后端写代码
- 用 Ollama 等本地后端在无云端 API 的环境下运行 Agent
- 用后台会话跑长任务并通过 wait/logs 管理与排查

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 34577 --> 34937
    line [34607, 34627, 34652, 34658, 34666, 34672, 34683, 34702, 34722, 34743, 34767, 34778, 34802, 34809, 34821, 34830, 34837, 34850, 34857, 34868, 34877, 34879, 34885, 34891, 34901, 34907]
```

2026-12-02 34,607 → 2026-12-31 34,907（+300）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e3381533c3a9` · [字段定义](../../DATASET.md)*
