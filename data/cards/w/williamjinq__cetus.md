# williamjinq/cetus

⭐ 151 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/williamjinq/cetus) · [官网](https://cetus.run) · 个人维护 · 中文 README

**macOS 桌面客户端：集中管理与审查多个 AI 编码代理的工作**

面向运行多个编码代理 CLI（Claude Code、Codex、DeepSeek Harness、OpenCode 等）的用户，提供统一的桌面端入口：复用已安装 CLI 的登录与工具、按卡片展示权限请求与问题、以看板管理会话审查状态。关键机制包括每会话独立 git worktree 实现并行编辑不冲突、定时自动化任务、长目标 Owner 模式（以文件记录记忆）、快捷键唤起的代理启动器、iPhone 远程审批（端到端加密配对）。限制：仅支持 macOS 13+ 且 Apple Silicon，处于早期开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多运行时统一客户端：复用已安装 CLI 的登录与工具
- 每会话独立 git worktree 支持多代理并行编辑同一仓库
- 定时任务与长目标 Owner 模式，以纯文件（GOAL.md 等）持久化记忆
- 屏幕上下文 OCR、本地会议转写、iPhone 远程审批

## 适用场景

- 同时使用多个编码代理 CLI 时统一处理权限请求与审查产出
- 把重复性提示词设置为定时任务并集中审查结果
- 在外出时通过 iPhone 审批代理的推送通知
- 给代理设定长期目标让其按计划自主运行并写周报

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Cetus is a desktop client for reviewing and managing the work of every agent you run — Claude Code, Codex, DeepSeek
> L36: - **Every runtime in one window.** Use the CLI you already have installed and signed in to. Cetus reuses its login,
> L88: - **30+ model providers** for the built-in runtime, including Anthropic, OpenAI, Google, Bedrock, Ollama, LM Studio

## 星数曲线

```mermaid
xychart-beta
    title "williamjinq/cetus 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 150 --> 154
    line [153, 152, 151, 151]
```

2026-12-09 153 → 2026-12-20 151（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7bc57f38a74f` · [字段定义](../../DATASET.md)*
