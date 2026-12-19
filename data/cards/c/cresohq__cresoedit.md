# cresohq/cresoedit

⭐ 39 · Rust · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/cresohq/cresoedit) · [官网](https://edit.creso.dev) · 组织维护

**面向开发者的原生 macOS 代码编辑器，内置多家编码 agent 接入**

用 Rust 与 GPUI 编写、GPU 渲染的原生 macOS 代码编辑器，无 Electron、非 VS Code fork。编辑器功能覆盖分屏、Git 分支/提交/diff/inline blame、集成终端、Quick Open、Tree-sitter 语法包扩展、19 个内置主题与自定义主题。AI 部分通过 ACP 协议在统一聊天 UI 接入六个 agent CLI（Codex、Claude Code、Cursor、Antigravity、OpenCode、Pi），支持会话中切换 provider/账户、查看改动文件 diff、技能斜杠命令、定时发送、Whisper 离线语音听写与 Piper 朗读；另有 Remote Companion 可从手机/浏览器继续 agent 会话。无遥测，MIT 许可，Apple Silicon 上通过 Homebrew cask 分发，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一聊天 UI 接入六个 agent CLI，可在会话中切换 provider 与多账户
- Changed files 列表展示 agent 编辑的文件与增删行数，可打开 diff，Codex 支持回滚文件编辑
- 本地 Whisper 离线听写与 Piper 语音朗读
- GPU 渲染、后台文件 I/O/索引/Git，发布版按固定性能预算校验

## 适用场景

- 在同一个编辑器里使用已有的 Codex/Claude Code 等订阅账号编码
- 从手机或浏览器继续、审批桌面上的 agent 会话
- 编辑大型 SQL 日志/压缩文件时保持流畅
- 无遥测环境下本地管理 Git 与 agent 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34: - **Truly native.** Written in Rust on GPUI and rendered on the GPU. No Electron, no WebView, and not a VS Code for
> L44: **Two ways to work with an agent.** Open the sidebar dock with `⌘L` to keep chat next to your code, or press `⌘I` t
> L62: Install, update, or locate every CLI under **Settings → Agents**. CresoEdit checks for CLI updates on startup and e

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `526cd1cad122` · [字段定义](../../DATASET.md)*
