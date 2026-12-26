# QwenLM/qwen-code

⭐ 31,585 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/QwenLM/qwen-code) · [官网](https://qwenlm.github.io/qwen-code-docs/en/users/overview) · 组织维护 · 中文 README

**面向开发者的终端 AI 编码代理，多接口多模型**

开源的 AI 编码代理，以终端为主要界面，同时提供桌面应用、Web UI、IDE 插件（VS Code/Zed/JetBrains）与聊天渠道集成。核心是 agent harness：SubAgents、Agent Teams、Auto-Memory、Skills、MCP、Hooks、沙箱与 Git worktree 隔离等机制内置。支持 OpenAI、Anthropic、Gemini、Qwen API 及本地模型（Ollama/vLLM），可在运行时切换；SDK 提供 TypeScript/Python/Java 集成，daemon 模式以 HTTP+SSE 共享会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,420 位贡献者
- 涨星:近 1 天 **+23**(自 20261016 起算)
- 安装:npm 包 `@qwen-code/qwen-code` 月下载 320,024
- 平台:WINDOWS / MACOS / LINUX / WEB · 协议:MCP / OLLAMA

## 能力要点

- 终端、桌面、Web、IDE、聊天多接口，headless 与 daemon 模式
- 多协议接入：OpenAI/Anthropic/Gemini/Qwen API 与本地模型，运行时可切换
- 内置 agent harness：SubAgents、Auto-Memory、Skills、MCP、Hooks、沙箱
- TypeScript/Python/Java SDK 与自动化脚本入口

## 适用场景

- 在终端用自然语言让代理解释、修改和审查代码
- CI/CD 或脚本中以 headless 模式批量执行编码任务
- 通过 MCP 与 LSP 扩展工具能力并接入既有开发流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **The open-source AI coding agent for your terminal, editor, desktop, browser, and chat.**
> L28: - **Multi-protocol** — Supports OpenAI, Anthropic, Gemini, and Qwen APIs. Any third-party provider or local model (

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/qwen-code 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 30900 --> 31647
    line [30962, 30988, 31010, 31038, 31059, 31088, 31104, 31121, 31137, 31164, 31194, 31251, 31286, 31313, 31339, 31360, 31390, 31404, 31441, 31464, 31481, 31496, 31513, 31532, 31542, 31565, 31585]
```

2026-11-27 30,962 → 2026-12-26 31,585（+623）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `140454c6838b` · [字段定义](../../DATASET.md)*
