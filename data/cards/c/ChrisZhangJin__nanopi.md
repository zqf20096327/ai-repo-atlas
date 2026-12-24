# ChrisZhangJin/nanopi

⭐ 31 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ChrisZhangJin/nanopi) · 个人维护 · 中文 README

**给老旧/低配 Linux 机器用的 ~4 MB 静态编译 agent CLI**

从 Pi 移植的 Rust 编码 agent 命令行工具，以单个约 4 MB 的静态二进制分发，面向没有 Node/Python 运行时的旧服务器与低资源设备（Alpine、CentOS 6 等）。提供流式工具调用（read/write/edit/bash）、ratatui TUI、JSONL 会话存储与按天/按容量修剪、SKILL.md 格式的 Agent Skills、Claude Code 协议风格的 hooks、-p 非交互模式及后台会话管理。通过 OpenAI 兼容端点或原生 Anthropic 接入模型，支持预编译二进制或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件静态 musl 二进制（~4 MB，UPX 后 1.6 MB），无运行时依赖
- 任意 OpenAI 兼容端点 + 原生 Anthropic，config.toml 中显式指定 provider/api_kind
- JSONL 追加式会话文件，按 keep_days 与 max_total_mb 自动修剪
- SKILL.md 发现与 /skill:name 展开，Claude Code 协议 hooks，-wasm 插件变体

## 适用场景

- 在 CentOS 6/Alpine 等无现代运行时的服务器上跑编码 agent
- 在树莓派或 Android (Termux) 等低资源设备上使用 CLI agent
- 需要无需 npm install 的单文件分发编码工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A coding-agent CLI you can `scp` onto a box that has no runtime —
> L35: - 🔌 **Multi-provider** — any OpenAI-compatible endpoint (DeepSeek, ollama, vLLM, …) plus native Anthropic; `provide
> L36: - 🛠 **Streaming tool calls** — `read` / `write` / `edit` / `bash`, rendered live in a ratatui TUI

## 星数曲线

```mermaid
xychart-beta
    title "ChrisZhangJin/nanopi 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-13", "2026-12-24"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-25 30 → 2026-12-24 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `50ccdb6be6f7` · [字段定义](../../DATASET.md)*
