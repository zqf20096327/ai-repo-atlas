# cresohq/cresoedit

⭐ 39 · Rust · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/cresohq/cresoedit) · [官网](https://edit.creso.dev) · 组织维护

**给开发者提供内置多 AI 编码 agent 的原生代码编辑器**

用 Rust/GPUI 编写、GPU 渲染的 macOS 与 Linux 原生代码编辑器，无 Electron。核心机制是把九个 agent CLI（Codex、Claude Code、Cursor、Copilot、OpenCode、Pi 等）接入统一聊天界面，可在对话中途切换 provider 或账户；Creso Pilot 按 agent:ready 标签逐个处理 GitHub issue 并产出 PR，支持 provider 降级重试、单条消息撤销、定时 Routines 与离线 Whisper 语音输入。编辑器提供 SSH 远程项目、Git、终端、19 个主题。提供 Linux/macOS 安装包与源码构建，GPL-3.0 许可，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个 agent CLI 统一到一个聊天 UI，可中途切换 provider 或账户
- Creso Pilot：按标签队列处理 issue，各自 Git worktree 运行并以 PR 收尾
- 单条回复撤销、变更文件统计、定时 Routines 与计划消息
- Rust/GPUI GPU 渲染，无 Electron 与 WebView，后台运行文件 I/O 与索引

## 适用场景

- 在同一个编辑器里并排使用 Claude Code 和 Codex
- 把打上 agent:ready 标签的 issue 自动跑成 PR 并审查合并
- 通过手机远程查看、批准或暂停正在运行的 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Run Claude Code and Codex side by side in a native code editor for Linux and macOS.
> L41: - **Bring your own agent.** Nine agent CLIs in one chat UI. Turn on the ones you use, switch provider or account mi
> L86: |Provider|CLI|Multiple accounts|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "cresohq/cresoedit 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 42
    line [6, 8, 9, 13, 15, 18, 32, 37, 38, 39]
```

2026-12-05 6 → 2026-12-19 39（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7d28f343d141` · [字段定义](../../DATASET.md)*
