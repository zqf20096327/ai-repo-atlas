# racetozero/kiss

⭐ 25 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/racetozero/kiss) · 个人维护

**极简终端编码 agent 工具，可接多模型并自动化任务**

用 Rust 编写的终端编码 agent（TUI），受 Pi 启发。内置 45 个 provider（含 OpenAI、Anthropic、Cursor、OpenRouter 等），支持 1000+ 目录模型与自定义 OpenAI 兼容 provider。提供持久会话（恢复/分支/导入导出）、本地与远程 MCP 服务器接入、定时循环与 autoresearch 自动化、决策模型与 advisor 模型机制，并可通过 Rust/Python/TypeScript/WASM/RPC 嵌入。本地运行、不收集遥测；提供 macOS/Linux/Windows 安装脚本与 Homebrew 安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 45 个 provider，支持 1000+ 目录模型与 OpenAI 兼容自定义 provider
- 持久会话管理：恢复、分支、压缩、导入导出，并兼容恢复 Pi/Claude Code/OpenAI Codex 会话
- 循环与 autoresearch 自动化：以基准度量驱动单步改动并自动提交或回退
- 可经 Rust、Python、TypeScript、WebAssembly、JSONL/WebSocket RPC 嵌入

## 适用场景

- 在终端里用 ChatGPT/Claude 订阅做编码任务
- 通过 /loop 定时循环让 agent 反复修复测试
- 用 autoresearch 基于基准自动做性能优化实验
- 在 SSH/服务器会话中通过设备登录运行编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: A ridiculously fast terminal coding agent that keeps the interface simple and gives you
> L14: KISS has 45 built-in providers. These include OpenAI Codex (ChatGPT
> L35: - **Automate long tasks.** Run scheduled loops, measured autoresearch, parallel
> L39: - **Build on it.** Embed KISS through Rust, Python, TypeScript, WebAssembly,

## 星数曲线

```mermaid
xychart-beta
    title "racetozero/kiss 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-26"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25]
```

2026-11-27 23 → 2026-12-26 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `279a61340a4f` · [字段定义](../../DATASET.md)*
