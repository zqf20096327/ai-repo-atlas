# dotcomjack/grux

⭐ 34 · Swift · MIT · 推送 2026-12-16 · [GitHub](https://github.com/dotcomjack/grux) · [官网](https://gruxai.com) · 个人维护

**可完全在 Mac 本地运行的 AI 代理，带 shell 撤销与明文日志**

面向 macOS 的开源 AI 代理应用，覆盖 37 项功能与 119 个工具：持久终端会话、并行 agent 群、iOS 模拟器构建、屏幕操作、会议转录与本地邮件/日历/通讯录等。关键机制：shell 工具在疑似破坏性命令前将项目快照到影子 git 仓库以支持 undo，所有命令写入明文日志。模型接入方式为自有 API key、任意 OpenAI 兼容端点、或经 Ollama 运行本地模型（Grux Local，Qwen 3.5 微调）。无账号、无服务器，凭据存于本机 Keychain。分发为 Grux.dmg 安装包，需 Apple silicon 与 macOS 14+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 破坏性命令前影子 git 快照，支持 undo 恢复文件
- 本地模型经 Ollama 运行，聊天不出本机，无需 API key
- 按 Mac 内存提供 2B/4B/9B 三档 Grux Local 模型（Qwen 3.5 微调，Apache-2.0）
- 部分功能依赖 Anthropic key 或 Claude Code CLI

## 适用场景

- 在 Mac 上本地运行 agent 处理终端任务且可撤销
- 不想把对话数据发给任何模型提供商
- 用 agent 搭建并运行 iOS 应用、整理邮件与会议记录

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: **Grux is an open source AI agent for macOS that can run entirely on your Mac,** on
> L6: it runs goes in a plain text log. Your own API key, any OpenAI-compatible endpoint you add
> L98: Anthropic API key, and Agents, Jax Command and Self-Upgrade run the Claude Code CLI

## 星数曲线

```mermaid
xychart-beta
    title "dotcomjack/grux 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-06", "2026-12-21"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-22 32 → 2026-12-21 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4ec52b3c0568` · [字段定义](../../DATASET.md)*
