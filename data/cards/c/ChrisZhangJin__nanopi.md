# ChrisZhangJin/nanopi

⭐ 31 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ChrisZhangJin/nanopi) · 个人维护 · 中文 README

**面向老旧/低配 Linux 的静态 Rust 编码 agent CLI**

nanopi 是从 Pi 移植的 Rust 编码 agent CLI，打包为约 4 MB 静态二进制（UPX 后 1.6 MB），无 Node/Python 运行时依赖，覆盖 glibc 2.12+（CentOS 6）与 musl 静态构建（Alpine 等）。提供 OpenAI 兼容端点与原生 Anthropic 接入、流式工具调用（read/write/edit/bash）、JSONL 会话、ratatui TUI、Agent Skills、hooks 协议、-p 非交互模式，预编译目标含 linux-x86_64、aarch64、Android、macOS、Windows 及 wasm 插件变体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件静态二进制，无 Node/Python/包管理器依赖
- OpenAI 兼容端点（DeepSeek、ollama、vLLM 等）加原生 Anthropic，config.toml 显式选择
- 流式工具调用 read/write/edit/bash，ratatui TUI 实时渲染
- JSONL 会话、Claude Code 协议 hooks、SKILL.md 技能发现

## 适用场景

- 在 CentOS 6 老服务器或 Alpine 容器里跑编码 agent
- 用 scp 部署到无法 npm install 的机器
- 在树莓派或 Android Termux 上进行终端编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A coding-agent CLI you can `scp` onto a box that has no runtime —
> L35: - 🔌 **Multi-provider** — any OpenAI-compatible endpoint (DeepSeek, ollama, vLLM, …) plus native Anthropic; `provide

## 星数曲线

```mermaid
xychart-beta
    title "ChrisZhangJin/nanopi 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-13", "2026-12-21"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-22 30 → 2026-12-21 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `eff6d5448365` · [字段定义](../../DATASET.md)*
