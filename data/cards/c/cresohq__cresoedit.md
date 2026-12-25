# cresohq/cresoedit

⭐ 53 · Rust · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/cresohq/cresoedit) · [官网](https://edit.creso.dev) · 组织维护

**跨平台原生代码编辑器，内置多个 AI 编码 Agent 并行运行**

用 Rust/GPUI 编写、GPU 渲染的代码编辑器，覆盖 Linux/macOS/Windows，不基于 Electron 或 VS Code。核心机制是统一聊天界面接入九个 Agent CLI（Codex、Claude Code、Cursor、Copilot 等），可在对话中途切换提供方或账号；Creso Pilot 按 agent:ready 标签逐个处理 GitHub issue 并产出 PR，经 gh CLI 完成 PR 审查、冲突修复与 CI 操作。编辑器部分提供 Quick Open、SSH 远程项目、无 LSP 的跳转定义、Git 操作与 19 个主题。Agent 功能需用户已有的各 CLI 订阅；远程伴侣默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个聊天 UI 接入九个 Agent CLI，支持对话中途切换提供方与账号
- Creso Pilot 按 agent:ready issue 队列在独立 Git worktree 中运行并产出 PR
- Provider fallback：某个 Agent 达到用量上限时由下一个继续同一 issue
- Whisper 离线语音输入提示词，可下载至 Large Turbo 模型

## 适用场景

- 在原生编辑器中并排使用多个 AI 编码 Agent
- 给 GitHub issue 打标签后让 Agent 自动产出 PR 并处理冲突
- 用手机通过 Remote Companion 审批工具权限和启动/暂停任务
- 在 Linux/macOS/Windows 上使用非 Electron 的原生代码编辑器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  One editor. Multiple AI agents.
> L44: - **Bring your own agent.** Nine agent CLIs in one chat UI. Turn on the ones you use, switch provider or account mi
> L53: **Label an issue. Press Play. Get a pull request.** Open the AI workspace (`⌘I`, `Ctrl+I` on Linux and Windows) → *

## 星数曲线

```mermaid
xychart-beta
    title "cresohq/cresoedit 星数(近 16 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 57
    line [6, 8, 9, 13, 15, 18, 32, 37, 38, 39, 40, 41, 42, 44, 49, 53]
```

2026-12-05 6 → 2026-12-25 53（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `000db66884c4` · [字段定义](../../DATASET.md)*
