# cresohq/cresoedit

⭐ 70 · Rust · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/cresohq/cresoedit) · [官网](https://edit.creso.dev) · 组织维护 · 中文 README

**Rust 原生跨平台代码编辑器，内置多 AI agent 集成**

用 Rust 与自有 UI kit 编写的原生代码编辑器，GPU 渲染，不依赖 Electron/WebView，支持 macOS、Linux 与 Windows。核心机制是在同一聊天界面接入九个 agent CLI（Codex、Claude Code、Cursor Agent、Copilot 等），复用用户已有订阅，可在对话中途切换 agent 或账号；支持逐条撤销 agent 修改、agent 互问。Creso Pilot 将标记的 GitHub issue 在独立 Git worktree 中处理并产出 PR。编辑器本体含 Quick Open、多光标、Git inline blame、远程 SSH 等功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单界面接入九个 agent CLI，支持中途切换 provider 或账号
- 逐条查看与撤销 agent 消息产生的代码变更
- Creso Pilot：issue 自动在独立 worktree 完成并提出 PR，用量超限时自动切换 agent
- 无 Electron/WebView 的 GPU 渲染原生实现，无遥测

## 适用场景

- 在同一编辑器里并排使用多个编码 agent 而不必切换工具
- 把一批 GitHub issue 批量交给 agent 自动完成成 PR
- 在低内存机器上运行带 AI agent 的代码编辑器
- 通过手机远程跟进和批准 agent 的操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9:  Run Claude Code and Codex side by side in a native code editor for Linux, macOS, and Windows.
> L27: - **Truly native.** Written in Rust on our own UI kit, `creso-kit`, and rendered on the GPU. No Electron, no WebVie
> L36: - **Agents:** OpenAI Codex, Claude Code, Google Antigravity, Cursor Agent, OpenCode, Pi, GitHub Copilot, Qwen Code,

## 星数曲线

```mermaid
xychart-beta
    title "cresohq/cresoedit 星数(近 23 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 75
    line [6, 8, 9, 13, 15, 18, 32, 37, 38, 39, 40, 41, 42, 44, 49, 53, 57, 60, 63, 66, 68, 69, 69]
```

2026-12-05 6 → 2027-01-02 69（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `727a81b8bd50` · [字段定义](../../DATASET.md)*
