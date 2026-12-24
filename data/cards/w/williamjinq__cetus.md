# williamjinq/cetus

⭐ 151 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/williamjinq/cetus) · [官网](https://cetus.run) · 个人维护 · 中文 README

**macOS 桌面客户端：统一管理与审批多个 coding agent 的工作**

Cetus 是面向 macOS 的桌面客户端，用于审阅和管理多个 agent 运行时（Claude Code、Codex、DeepSeek Harness、OpenCode、Grok Build、Kimi CLI、Antigravity 及内置运行时）的工作产出。核心机制：权限提示与问题以卡片形式集中呈现、In progress/Needs review/Done 审阅看板、按会话的 git worktree 实现并行运行互不冲突、定时任务（cron/at/every/daily）落回同一看板、全局热键唤起的 Quick Launcher 附带屏幕上下文（Apple Vision 本地 OCR）。要求 Apple Silicon 与 macOS 13+，以 dmg 安装包分发，复用用户已登录的 CLI 账号。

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

- 一个窗口接入多种 agent 运行时，复用已安装 CLI 的登录与工具
- 按会话 git worktree 支持多 agent 并行编辑同一仓库
- 定时/重复任务与长周期目标（Owners）自动排程并产出周报
- iPhone 伴侣应用经端到端加密配对，锁屏可审批

## 适用场景

- 同时使用多个 coding agent 时统一处理权限提示与审阅
- 把常用提示词设为定时任务并集中查看结果
- 让 agent 长期推进一个目标并按周审查进展

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Cetus is a desktop client for reviewing and managing the work of every agent you run — Claude Code, Codex, DeepSeek
> L36: - **Every runtime in one window.** Use the CLI you already have installed and signed in to. Cetus reuses its login,

## 星数曲线

```mermaid
xychart-beta
    title "williamjinq/cetus 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 150 --> 154
    line [153, 152, 151, 151]
```

2026-12-09 153 → 2026-12-24 151（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5d0f84a1c3fb` · [字段定义](../../DATASET.md)*
