# williamjinq/cetus

⭐ 151 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/williamjinq/cetus) · [官网](https://cetus.run) · 组织维护 · 中文 README

**macOS 桌面客户端：统一管理多个 coding agent 运行时的审查与调度**

面向在 Mac 上同时运行多个 AI 编码 agent 的开发者，把 Claude Code、Codex、DeepSeek Harness、OpenCode 等运行时收进一个桌面应用。核心机制：复用已安装 CLI 的登录与工具、权限提示与计划以卡片形式集中应答、按 In progress/Needs review/Done 看板审查产出、每会话独立 git worktree 支持并行编辑同一仓库。另提供全局热键唤起、cron/at 定时任务、iPhone 远程伴侣（端到端加密配对）、屏幕 OCR 与本地会议转写（均默认关闭）。要求 Apple Silicon 与 macOS 13+。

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

- 一个窗口接入多个已安装的 agent 运行时，复用其登录与模型
- 权限提示/提问/计划集中为卡片应答，产出进入审查看板
- 按会话的 git worktree，多 agent 并行编辑同一仓库
- at/every/cron/daily 定时任务与 QR 配对的 iPhone 远程审批

## 适用场景

- 同时跑 Claude Code 和 Codex 时在一个地方回复权限提示和审查结果
- 把常用提示词设为定时任务，产物统一进入待审看板
- 用全局热键在任意应用上直接向 agent 提问并带上当前屏幕上下文
- 通勤时用 iPhone 审批 agent 的 git push 或回答其提问

## 场景标签

`编码 Agent` `语音识别` `OCR` · 领域:编码与开发

## 证据(README 行号)

> L5:  Cetus is a desktop client for reviewing and managing the work of every agent you run — Claude Code, Codex, DeepSeek
> L30: Cetus is built for the human side of the loop: a real desktop app where every agent's work is easy to read, easy to
> L36: - **Every runtime in one window.** Use the CLI you already have installed and signed in to. Cetus reuses its login,

## 星数曲线

```mermaid
xychart-beta
    title "williamjinq/cetus 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 150 --> 154
    line [153, 152, 151, 151]
```

2026-12-09 153 → 2026-12-19 151（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `868f81f0333b` · [字段定义](../../DATASET.md)*
