# gi-dellav/zerostack

⭐ 1,811 · Rust · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/gi-dellav/zerostack) · [官网](https://gi-dellav.github.io/zerostack/) · 个人维护

**开发者用的 Rust 轻量终端编程 agent**

以 Rust 编写的终端编程 agent，面向希望在终端内使用 LLM 完成编码任务的开发者。核心机制包括：多 provider 接入（OpenRouter 默认）、五级权限模式与 per-tool glob 规则、会话保存/恢复与上下文自动压缩、15 种可切换系统提示模式（code/plan/review/debug 等）、MCP 服务器支持、Markdown 持久记忆与子代理并行探索。可选 bubblewrap/zerobox 沙箱隔离 bash 命令。README 称内存占用约 16MB；Windows 支持未经测试。提供脚本、cargo、Homebrew、Nix 安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五级权限模式与 per-tool glob 规则、会话内允许清单
- 15 种内置提示模式与 brainstorm→plan→code→review 链式推进
- MCP 服务器接入、子代理并行、Markdown 跨会话记忆
- bubblewrap/zerobox 沙箱与网络命名空间隔离选项

## 适用场景

- 在终端里让 LLM agent 读写代码、跑测试、做重构
- 以只读或受限权限模式让 agent 做代码审查与安全审查
- 在低配机器上运行内存占用小的编程 agent

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L4: Minimal coding agent written in Rust, inspired by pi and opencode.
> L12: - **Multi-provider**: OpenRouter, OpenAI (API key or ChatGPT subscription login), Anthropic, Gemini, Ollama, plus c
> L17: - **Prompts system**: switch between system prompt modes at runtime (`code`, `plan`, `review`, `debug`, etc.) to ta

## 星数曲线

```mermaid
xychart-beta
    title "gi-dellav/zerostack 星数(近 25 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1756 --> 1816
    line [1763, 1761, 1764, 1765, 1766, 1765, 1768, 1780, 1784, 1785, 1786, 1789, 1790, 1791, 1793, 1796, 1798, 1801, 1807, 1806, 1807, 1808, 1810, 1811, 1811]
```

2026-11-30 1,763 → 2026-12-29 1,811（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ac01ca9b8673` · [字段定义](../../DATASET.md)*
