# cresohq/cresoedit

⭐ 69 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/cresohq/cresoedit) · [官网](https://edit.creso.dev) · 组织维护 · 中文 README

**原生跨平台代码编辑器，集成多个 AI 编码 agent**

用 Rust/GPUI 编写、GPU 渲染、不基于 Electron 与 VS Code 的代码编辑器，覆盖 Linux、macOS、Windows。核心机制是把九个 agent CLI（Codex、Claude Code、Cursor、Copilot 等）接入统一聊天界面，可在对话中切换提供方与账号；Creso Pilot 按 agent:ready 标签逐个处理 GitHub issue 并产出 PR。编辑器部分提供 Quick Open、SSH 远程项目、Git 操作、终端与任务等常规功能，文件 I/O 与索引在后台运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个 agent CLI 集成于同一聊天界面，支持会话中切换提供方与账号
- Creso Pilot 按 agent:ready 标签逐个处理 issue，以 Git worktree 隔离运行并产出 PR
- Rust/GPUI 原生实现，GPU 渲染，无 Electron 与 WebView
- 支持 SSH 远程项目、内嵌 Git、终端任务与远程手机伴侣

## 适用场景

- 在一个编辑器里同时使用多个 AI 编码 agent 并对比改动
- 把带标签的 GitHub issue 批量交给 agent 生成 pull request
- 通过手机远程查看、审批和暂停 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  One editor. Multiple AI agents.
> L45: - **Truly native.** Written in Rust on GPUI and rendered on the GPU. No Electron, no WebView, and not a VS Code for
> L46: - **Bring your own agent.** Nine agent CLIs in one chat UI. Turn on the ones you use, switch provider or account mi

## 星数曲线

```mermaid
xychart-beta
    title "cresohq/cresoedit 星数(近 22 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 75
    line [6, 8, 9, 13, 15, 18, 32, 37, 38, 39, 40, 41, 42, 44, 49, 53, 57, 60, 63, 66, 68, 69]
```

2026-12-05 6 → 2027-01-01 69（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `10ada7b496c6` · [字段定义](../../DATASET.md)*
