# benthamite/codex

⭐ 17 · Emacs Lisp · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/benthamite/codex) · [官网](https://stafforini.com/notes/codex/) · 个人维护

**在 Emacs 中集成 OpenAI Codex CLI 的扩展包**

codex.el 为 Emacs 用户提供 Codex CLI 的编辑器内集成：在编辑器内启动、恢复、分叉会话，发送带文件/行号上下文的提示、区域/缓冲区内容、文件路径、图片与错误点请求，并可管理多个命名实例。默认经 eat 终端后端运行 Codex TUI，亦支持 app-server 原生渲染与可选 vterm 后端；通过 hooks 接收生命周期事件并在等待输入时发桌面通知，可在线切换模型、推理力度、沙箱模式等配置。要求 Emacs 28.1+ 及已安装的 Codex CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话管理：启动/恢复/分叉，多命名实例单独或批量终止
- 发送自由提示、文件/行上下文、区域或整个缓冲区、图片与 error-at-point 请求
- 自动配置 Codex CLI hooks，接收生命周期事件并桌面通知
- transient 菜单在线切换模型、推理力度、沙箱与审批策略

## 适用场景

- 在 Emacs 内不切窗口地与 Codex CLI 协作编码
- 同时在多个项目中运行并管理多个 Codex 会话
- 把当前缓冲区、选中区域或报错点作为上下文发给 Codex

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: `codex.el` provides an Emacs interface to the OpenAI Codex CLI, running Codex through the native app-server renderer
> L5: The package uses eat by default, can render natively through `app-server`, and can use vterm if you install it separ
> L49: - The Codex CLI must be installed and available in your `PATH`.

## 星数曲线

```mermaid
xychart-beta
    title "benthamite/codex 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 17, 17]
```

2026-12-04 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a7950598ccbc` · [字段定义](../../DATASET.md)*
