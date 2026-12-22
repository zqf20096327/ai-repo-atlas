# cresohq/cresoedit

⭐ 42 · Rust · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/cresohq/cresoedit) · [官网](https://edit.creso.dev) · 组织维护

**面向开发者的原生代码编辑器，内置多 AI Agent 运行**

用 Rust/GPUI 编写、GPU 渲染的 macOS/Linux 代码编辑器，不含 Electron 与 WebView。核心机制：统一的聊天界面接入九个 Agent CLI（Codex、Claude Code、Cursor Agent、Copilot、OpenCode、Pi、Qwen Code、Grok、Antigravity），可在对话中切换 provider 或账号；Creso Pilot 按 agent:ready 标签逐个处理 GitHub issue 并产出 PR，提供 provider 回退、定时任务、离线语音输入（Whisper）与手机端 Remote Companion。编辑器功能（Git、终端、SSH 远程、多光标、19 主题）独立于 Agent 可用。GPL-3.0 许可。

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

- 单一聊天 UI 接入九个 Agent CLI，支持中途切换 provider/账号
- Creso Pilot 将 agent:ready issue 转为 PR，含 provider 回退与定时 Routines
- GPU 渲染原生实现，文件 I/O、索引、Git 在后台运行
- Remote Companion 通过二维码配对手机，默认关闭不开端口

## 适用场景

- 在同一编辑器里并行运行多个编程 Agent 并审查其改动
- 让 Agent 逐个处理标记好的 GitHub issue 并产出 PR
- 通过手机远程查看和操控桌面上的 Agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L41: - **Truly native.** Written in Rust on GPUI and rendered on the GPU. No Electron, no WebView, and not a VS Code for
> L42: - **Bring your own agent.** Nine agent CLIs in one chat UI. Turn on the ones you use, switch provider or account mi

## 星数曲线

```mermaid
xychart-beta
    title "cresohq/cresoedit 星数(近 13 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 3 --> 45
    line [6, 8, 9, 13, 15, 18, 32, 37, 38, 39, 40, 41, 42]
```

2026-12-05 6 → 2026-12-22 42（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f39c570fae99` · [字段定义](../../DATASET.md)*
