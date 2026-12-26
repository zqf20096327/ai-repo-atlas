# cresohq/cresoedit

⭐ 57 · Rust · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/cresohq/cresoedit) · [官网](https://edit.creso.dev) · 组织维护

**内嵌多家 AI 编码 Agent 的原生跨平台代码编辑器**

用 Rust/GPUI 编写、GPU 渲染的代码编辑器，覆盖 Linux/macOS/Windows，无 Electron、非 VS Code fork。核心机制是在统一聊天 UI 中运行九个 Agent CLI（Codex、Claude Code、Cursor Agent、Copilot、OpenCode、Pi、Qwen Code、Grok Build、Antigravity），可在对话中途切换 provider 或账号；Creso Pilot 按 `agent:ready` 标签逐个处理 GitHub issue，在独立 Git worktree 中运行并以 PR 收尾，支持 provider 降级重试、PR 审查与冲突修复。编辑器提供 Quick Open、SSH 远程项目、Git 集成、终端、19 个主题等；Agent 功能需用户已有对应 CLI 订阅或账号，Pi 运行需 Node.js 22.19+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个 Agent CLI 统一聊天 UI，可在对话中途切换 provider/账号
- Creso Pilot 按 agent:ready 标签自动处理 issue 并产出 PR，带 provider 降级链
- 自带本地 Whisper 离线语音输入与词汇表
- Remote Companion 通过 QR 配对手机，默认关闭、端口不开放

## 适用场景

- 在同一个编辑器里搭配使用已订阅的多家编码 Agent
- 把打好标签的 issue 队列交给 Agent 批量转成 PR 并审查合并
- 在手机上远程查看和批准 Agent 的回复与工具权限
- 在本地模型服务器上运行 Claude Code/Codex 等 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L44: - **Bring your own agent.** Nine agent CLIs in one chat UI. Turn on the ones you use, switch provider or account mi
> L86: ### Supported agents
> L90: |Provider|CLI|Multiple accounts|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "cresohq/cresoedit 星数(近 17 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1 --> 62
    line [6, 8, 9, 13, 15, 18, 32, 37, 38, 39, 40, 41, 42, 44, 49, 53, 57]
```

2026-12-05 6 → 2026-12-26 57（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e9cb0c5ed3ef` · [字段定义](../../DATASET.md)*
