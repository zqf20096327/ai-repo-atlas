# MiniMax-AI/minimax-code

⭐ 2,721 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/MiniMax-AI/minimax-code) · [官网](https://code.minimax.cn/about) · 组织维护 · 中文 README

**面向开发者的开源编程 agent 运行时：终端 TUI、CLI、SDK 与 ACP 服务器**

MiniMax Code（mcode）将交互式终端编程 agent 与进程内 agentic 运行时组合在一起，提供 TUI、无头 CLI（exec 与 diff review）、TypeScript/Python SDK、ACP 编辑器服务器，以及 Bunny 多工作线协调器（SQLite 状态账本、Spaces、Assignments）。默认启用 QuickJS WASM 的 PTC 工具编排以批量调用并压缩输出，支持自动 compaction、子 agent、后台任务与远程 MCP OAuth。可通过 MiniMax 账号登录，或以四协议 BYOK（OpenAI/Anthropic/Gemini 等）接入第三方端点。提供 macOS/Windows 安装包与脚本安装，npm 全局安装需 Node.js 22.19+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多形态入口共享同一本地运行时：TUI、无头 CLI、TS/Python SDK、ACP 服务器
- 默认 QuickJS WASM PTC 编排：批量工具调用并在本地过滤大输出
- 四协议 BYOK 接入（anthropic-messages/openai-completions/openai-responses/generative-ai）与多 key 轮换
- Bunny 协调器（Preview）：SQLite 状态账本、Spaces 工作线与委托 Assignments

## 适用场景

- 在终端中交互式完成编码、计划与 diff 审查
- 在 CI 流水线中以结构化输出运行无头 agent 任务
- 从 Node.js 或 Python 应用嵌入编程 agent 能力
- 通过 ACP 在 Zed、JetBrains、Neovim 等编辑器中接入

## 场景标签

`编码 Agent` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Open-source agentic coding harness and local runtime — terminal TUI, headless CLI, TypeScript &amp; Python SDKs, AC
> L22: **MiniMax Code (`mcode`, v0.8.5)** pairs an interactive terminal coding agent with an in-process agentic runtime. U
> L28: |**Multi-Surface Runtime**|Interactive terminal TUI (`mcode`), headless CI runner (`mcode exec` & `exec review`), o

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/minimax-code 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2177 --> 2770
    line [2226, 2230, 2236, 2248, 2255, 2258, 2266, 2268, 2270, 2268, 2271, 2272, 2288, 2294, 2299, 2300, 2305, 2311, 2324, 2337, 2364, 2381, 2393, 2415, 2721, 2721]
```

2026-11-12 2,226 → 2026-12-11 2,721（+495）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `78968fc26046` · [字段定义](../../DATASET.md)*
