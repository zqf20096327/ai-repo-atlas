# Pref2rence/tars

⭐ 4 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Pref2rence/tars) · [官网](tars.inceptae.com) · 个人维护

**面向终端与脚本用户的单二进制终端 AI 编码代理**

Rust 编写的终端 AI 代理，以单一原生二进制发布，无需 Node.js/Python/Bun 运行时；提供交互式 TUI 与可脚本化的无头 CLI 两种形态。内置 macOS Seatbelt 与 Linux Bubblewrap 的 fail-closed 沙箱、SQLite WAL 持久化会话、/diff 与 /rewind 回滚检查点、输出溢出与零-LLM 压缩的长上下文管理，并支持 MCP 服务器与作用域子代理。项目处于早期阶段（v0.3.2），Windows 功能未完全实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制原生分发，零 Node.js/Python/Bun 运行时依赖
- macOS Seatbelt 与 Linux bwrap+seccomp-BPF 的 fail-closed 沙箱与隔离 0600 凭据存储
- SQLite WAL 会话持久化、崩溃修复与 turn 级 /diff /rewind 回滚
- 接入 OpenAI、Anthropic 与自定义端点，支持图像输入、MCP 与子代理

## 适用场景

- 在终端里以对话方式浏览、编辑仓库文件并执行 shell 命令
- 用无头 CLI 管道处理 git diff 做代码评审或仓库摘要
- 在需要沙箱隔离与凭据保护的 CI/自动化环境中运行代理任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: TARS is a fast, lightweight AI agent written in Rust and shipped as a single native binary—no Node.js, Python, or B
> L23: - **Multi-protocol, multimodal & multi-agent:** OpenAI, Anthropic, and custom endpoints, image inputs, MCP servers,

## 星数曲线

```mermaid
xychart-beta
    title "Pref2rence/tars 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-15 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `25165beec444` · [字段定义](../../DATASET.md)*
