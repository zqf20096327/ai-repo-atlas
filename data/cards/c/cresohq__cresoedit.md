# cresohq/cresoedit

⭐ 63 · Rust · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/cresohq/cresoedit) · [官网](https://edit.creso.dev) · 组织维护

**内置多个 AI agent CLI 的原生跨平台代码编辑器**

以 Rust/GPUI 编写、GPU 渲染的代码编辑器，提供 Linux/macOS/Windows 安装包，不基于 Electron，也非 VS Code 分支。核心机制是把九个 agent CLI（Codex、Claude Code、Cursor、Copilot、OpenCode、Pi 等）整合进同一聊天界面，可中途切换 provider 或账号；Creso Pilot 按 agent:ready 标签逐个处理 GitHub issue 并产出 PR，支持 provider 顺序回退。编辑器部分提供多光标、Git 集成、SSH 远程项目、终端任务等常规功能，Claude Code/Pi 适配器需 Node.js。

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

- 九个 agent CLI 集成于统一聊天 UI，支持中途切换 provider/账号
- Creso Pilot 按 agent:ready 标签自动跑 issue 并产出 PR，含 provider 回退
- 自定模型服务器：LM Studio/llama.cpp/Anthropic Messages API/Responses API，Ollama 本地模型
- Whisper 离线语音输入与 Remote Companion 手机端远程控制

## 适用场景

- 在同一编辑器里对比使用多个编程 agent 并审查各自改动
- 把带 agent:ready 标签的 GitHub issue 批量转成 PR
- 用本地模型服务器（LM Studio/llama.cpp/Ollama）驱动 agent
- 通过手机远程查看/批准 agent 的对话与工具权限

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  One editor. Multiple AI agents.
> L45: - **Truly native.** Written in Rust on GPUI and rendered on the GPU. No Electron, no WebView, and not a VS Code for
> L46: - **Bring your own agent.** Nine agent CLIs in one chat UI. Turn on the ones you use, switch provider or account mi

## 星数曲线

```mermaid
xychart-beta
    title "cresohq/cresoedit 星数(近 19 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1 --> 68
    line [6, 8, 9, 13, 15, 18, 32, 37, 38, 39, 40, 41, 42, 44, 49, 53, 57, 60, 63]
```

2026-12-05 6 → 2026-12-28 63（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fd58e8c26c87` · [字段定义](../../DATASET.md)*
