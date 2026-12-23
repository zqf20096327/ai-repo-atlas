# guanyilun/agent-sh

⭐ 68 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/guanyilun/agent-sh) · [官网](https://agent-sh.dev) · 个人维护

**可组合 agent 运行时：终端里一键接入任意 agent 后端**

以 shell 形式提供的前端运行时：基于 node-pty 的常规 shell（支持 rc 配置、别名、vim/tmux），行首键入 `>` 即可调用已看到 cwd、上一条命令及其输出的 agent。内置轻量 agent `ash`，可对接任意 OpenAI 兼容 API；通过 pi/claude-code/opencode 三个内建 bridge 可替换后端而保持前端不变。前端亦可替换为 ashi（chat TUI）或 asHub（第三方 Electron 桌面应用）。核心为事件总线内核加扩展层（工具、内容变换、斜杠命令、主题），以 npm 包分发，要求 Node.js 22+，交互 shell 仅支持 bash/zsh/fish，Windows 需经 WSL 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端 shell 中 `>` 一键切换到已感知 shell 上下文的 agent
- 内置 `ash` agent 支持任意 OpenAI 兼容 API，内建 openrouter/openai/deepseek/ollama 等 provider
- pi/claude-code/opencode 三个 bridge 可在运行时切换 agent 后端
- 事件总线内核 + 扩展层，前端与后端均可替换组合

## 适用场景

- 在熟悉 shell 工作流中随时让 agent 解释报错、起草 commit message
- 已在用 claude-code/opencode 等编码 agent，希望保留同一终端流程下换用后端
- 通过 OPENAI_BASE_URL 接入本地模型服务驱动的编码 agent
- 以库形式（createCore）把 agent 运行时嵌入自己的前端应用

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: A composable agent runtime — pair any frontend with any agent backend, over one shared extension layer.
> L181: At agent-sh's center is a pure kernel — a typed event bus, a named-handler registry, and an extension loader — tha
> L183: The frontend and the agent backend are both just components on the bus, so you **mix and match** them freely — wir

## 星数曲线

```mermaid
xychart-beta
    title "guanyilun/agent-sh 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-17", "2026-12-23"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-24 67 → 2026-12-23 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `45cfba458a15` · [字段定义](../../DATASET.md)*
