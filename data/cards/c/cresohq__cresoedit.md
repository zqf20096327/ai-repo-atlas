# cresohq/cresoedit

⭐ 49 · Rust · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/cresohq/cresoedit) · [官网](https://edit.creso.dev) · 组织维护 · 中文 README

**内嵌多个 AI 编码代理的跨平台原生代码编辑器**

以 Rust/GPUI 编写、GPU 渲染的代码编辑器，提供 Linux/macOS/Windows 安装包。核心机制是通过 ACP/CLI 接入九个编码代理（Codex、Claude Code、Cursor、OpenCode、Copilot、Qwen Code、Grok 等），在统一聊天 UI 中切换提供方与账户；Creso Pilot 按 agent:ready 标签逐个处理 GitHub issue 并生成 PR，含提供方回退、PR 审查/合并、CI 查看与手机端远程控制。无遥测，GPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个聊天 UI 接入九个代理 CLI，可中途切换提供方或账户
- Creso Pilot：自动处理 agent:ready issue 并产出 PR，含提供方回退
- Remote Companion：手机端查看/控制代理会话，默认关闭、一次性配对码
- Rust/GPUI 原生实现，无 Electron，后台执行文件 I/O、索引与 Git

## 适用场景

- 在同一编辑器中使用多个 AI 编码代理并对比其改动
- 把带标签的 GitHub issue 批量交给代理实现为 PR
- 通过手机远程批准代理的工具权限与计划

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  One editor. Multiple AI agents.
> L7:  Run Claude Code and Codex side by side in a native code editor for Linux, macOS, and Windows.
> L43: - **Truly native.** Written in Rust on GPUI and rendered on the GPU. No Electron, no WebView, and not a VS Code for
> L44: - **Bring your own agent.** Nine agent CLIs in one chat UI. Turn on the ones you use, switch provider or account mi

## 星数曲线

```mermaid
xychart-beta
    title "cresohq/cresoedit 星数(近 15 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 53
    line [6, 8, 9, 13, 15, 18, 32, 37, 38, 39, 40, 41, 42, 44, 49]
```

2026-12-05 6 → 2026-12-24 49（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1183c1ef9c5b` · [字段定义](../../DATASET.md)*
