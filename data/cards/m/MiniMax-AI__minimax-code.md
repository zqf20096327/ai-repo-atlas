# MiniMax-AI/minimax-code

⭐ 4,139 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/MiniMax-AI/minimax-code) · [官网](https://code.minimax.cn/about) · 组织维护 · 中文 README

**开源 agentic 编码 harness 与本地运行时（TUI/CLI/SDK/ACP）**

MiniMax Code（mcode）将交互式终端编码 agent 与进程内 agentic 运行时组合：提供终端 TUI、headless CLI、TypeScript 与 Python SDK、ACP 服务器及 Bunny 多工作线协调器（预览）。接入方式为 MiniMax 账号/Token Plan 或 4 协议 BYOK（OpenAI、Anthropic、Gemini 协议）。关键机制包括默认开启的 QuickJS WASM 编程式工具调用（run_code）、token 预算自动压缩、子代理与后台任务、远程 MCP OAuth 与插件系统。兼容 Node.js 22.19+ 等版本，MIT 许可；Alpine/musl 不受一键安装器支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认开启的 QuickJS WebAssembly 编程式工具调用（run_code）批量执行 read/grep/glob/web_fetch
- 多表面运行时：TUI、headless CLI、TS/Python SDK、ACP 编辑器服务器
- 4 协议 BYOK 接入第三方与自托管端点，支持多 key 轮换
- Bunny 协调器（预览）：SQLite 工作状态账本、Spaces 工作线与 Assignments 委派

## 适用场景

- 在终端中进行日常编码、计划与 diff 审查
- 在 CI 流水线中运行结构化输出的 headless 自动化任务
- 从 Node.js 或 Python 应用中嵌入多轮编码 agent 线程
- 在 Zed/JetBrains/Neovim 等编辑器中通过 ACP 接入 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  Open-source agentic coding harness and local runtime — terminal TUI, headless CLI, TypeScript &amp; Python SDKs, AC
> L23: **MiniMax Code (`mcode`, v0.8.5)** pairs an interactive terminal coding agent with an in-process agentic runtime. U
> L29: |**Multi-Surface Runtime**|Interactive terminal TUI (`mcode`), headless CI runner (`mcode exec` & `exec review`), o

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/minimax-code 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2110 --> 4323
    line [2294, 2299, 2300, 2305, 2311, 2324, 2337, 2364, 2381, 2393, 2415, 2721, 3131, 3413, 3489, 3546, 3618, 3643, 3752, 3893, 3923, 3943, 3973, 3990, 4014, 4040, 4139]
```

2026-11-27 2,294 → 2026-12-26 4,139（+1,845）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `97d9da56f8e4` · [字段定义](../../DATASET.md)*
