# williamjinq/cetus

⭐ 154 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/williamjinq/cetus) · [官网](https://cetus.run) · 个人维护

**macOS 桌面客户端：统一管理多个编码 agent 运行时**

Cetus 是一款 macOS 桌面应用，把 Claude Code、Codex、DeepSeek Harness 等多个 agent CLI 运行时汇总到同一窗口：复用用户已安装并登录的 CLI 的账号、模型与工具，提供统一的通知与审批收件箱、评审看板（In progress/Needs review/Done）、按会话的 git worktree 并行运行、定时自动化任务（at/every/cron）、全局热键快速启动器，以及 iPhone 配套应用通过端到端加密配对处理审批。另提供 RSI 项目（带试运行机制的自改进循环，标注为 beta）。需 Apple Silicon Mac 与 macOS 13+，通过 dmg 安装。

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

- 一个窗口接入多个已安装的 agent CLI 运行时，复用其登录与模型
- 审批、提问、待评审工作统一收件箱，支持 iPhone 锁屏审批
- 按会话 git worktree 实现多 agent 并行编辑同一仓库
- 内置运行时支持 30+ 模型提供方；屏幕上下文经 Apple Vision 本地 OCR

## 适用场景

- 同时使用 Claude Code 与 Codex 时集中处理权限请求与任务评审
- 把重复提示词设为 cron 定时任务并在看板回收结果
- 多 agent 并行改同一个仓库而互不冲突
- 在手机上审批 agent 的 git push 等操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L47: Cetus is built for the human side of the loop: a real desktop app where every agent's work is easy to read, easy to
> L55: - **Every runtime in one window.** Use the CLI you already have installed and signed in to. Cetus reuses its login,
> L99: - **30+ model providers** for the built-in runtime, including Anthropic, OpenAI, Google, Bedrock, Ollama, LM Studio

## 星数曲线

```mermaid
xychart-beta
    title "williamjinq/cetus 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-16", "2026-12-18", "2026-12-28", "2026-12-30"]
    y-axis "stars" 150 --> 155
    line [153, 152, 151, 153, 154]
```

2026-12-09 153 → 2026-12-30 154（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `42d2c33ac9e1` · [字段定义](../../DATASET.md)*
