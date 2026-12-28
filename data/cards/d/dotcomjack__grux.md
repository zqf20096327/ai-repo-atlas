# dotcomjack/grux

⭐ 34 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/dotcomjack/grux) · [官网](https://gruxai.com) · 个人维护

**macOS 本地优先的开源 AI agent：执行 shell/邮件/日历等任务且可撤销**

面向 macOS 用户的单窗口 agent 应用，声称 37 项功能、119 个工具，覆盖终端会话、iOS 模拟器构建、屏幕操作、会议转录、邮件/日历/笔记等。模型接入三条路：用户自备 API key、任意 OpenAI 兼容端点、或经 Ollama 运行本地模型 Grux Local（Qwen 3.5 微调，2B/4B/9B 按内存分档）。关键机制：破坏性命令前做 shadow git 快照以支持 undo、明文命令日志、命令需 Approvals 确认、无 Grux 账号与服务器。需 Apple silicon 与 macOS 14+。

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

- 破坏性 shell 命令前自动快照到 shadow git，支持 undo 恢复文件
- 本地模型 Grux Local（Qwen 3.5 微调，2B/4B/9B 按 Mac 内存分档），经 Ollama 加载
- 并行 agent swarm、iOS 应用脚手架与模拟器运行、设备端说话人分离转录
- 无账号无中间服务器，凭据存 Keychain，支持 Self-Upgrade 且默认 ask-first

## 适用场景

- 在 Mac 上用本地模型执行文件、终端与日常任务且可撤销
- 不想让聊天内容经过任何模型服务商
- 让 agent 搭建并运行 iOS 模拟器应用、管理邮件日历

## 场景标签

`编码 Agent` `AI 助手` `多智能体` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Grux is an open source AI agent for macOS that can run entirely on your Mac,** on
> L6: it runs goes in a plain text log. Your own API key, any OpenAI-compatible endpoint you add
> L111: Grux's own local model, for when you want chat on your Mac and no key at all. It is

## 星数曲线

```mermaid
xychart-beta
    title "dotcomjack/grux 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-06", "2026-12-28"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-29 33 → 2026-12-28 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `c8d23f472312` · [字段定义](../../DATASET.md)*
