# ChrisZhangJin/nanopi

⭐ 31 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ChrisZhangJin/nanopi) · 个人维护 · 中文 README

**面向老旧/低配 Linux 的 ~4 MB 静态 Rust 编码 agent CLI**

从 Pi 移植的 Rust 编码 agent 命令行工具，单个约 4 MB 静态二进制，无需 Node/Python 运行时，覆盖 glibc 2.12+（CentOS 6）、Alpine musl、Android Termux 等环境。提供流式工具调用（read/write/edit/bash）、ratatui TUI、JSONL 会话、SKILL.md 技能发现、Claude Code 协议 hooks、-p 非交互模式与后台会话；支持任意 OpenAI 兼容端点及原生 Anthropic，预编译产物覆盖 6 个平台，亦可源码构建。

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

- 单文件 ~4 MB 静态二进制，零运行时依赖，scp 即用
- 支持任意 OpenAI 兼容端点（DeepSeek/ollama/vLLM）与原生 Anthropic
- 流式工具调用与 ratatui TUI，JSONL 会话与自动清理策略
- SKILL.md 技能发现与 Claude Code 协议 hooks

## 适用场景

- 在无法 npm install 的老服务器或 Alpine 容器里运行编码 agent
- 在树莓派或 Android 手机（Termux）上使用 CLI 编码助手
- 需要多供应商切换的轻量终端 LLM 编码工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A coding-agent CLI you can `scp` onto a box that has no runtime —
> L34: - 🧬 **PI-parity** — mirrors Pi's surface: JSONL sessions, hooks, skills, `-p`, `/fork`, `/resume`
> L35: - 🔌 **Multi-provider** — any OpenAI-compatible endpoint (DeepSeek, ollama, vLLM, …) plus native Anthropic; `provide

## 星数曲线

```mermaid
xychart-beta
    title "ChrisZhangJin/nanopi 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-13", "2026-12-19"]
    y-axis "stars" 29 --> 32
    line [31, 30, 31, 31]
```

2026-11-20 31 → 2026-12-19 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `dacaa5861b10` · [字段定义](../../DATASET.md)*
