# xenodium/agent-shell

⭐ 2,181 · Emacs Lisp · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**Emacs 里的 AI agent 接入客户端：在 Emacs 缓冲区中运行 26 种 agent**

基于 Agent Client Protocol（ACP）的 Emacs 包，将外部 AI coding agent 接入 Emacs：以原生缓冲区与按键绑定运行 agent 会话，不做终端仿真。声明当前支持 26 个 agent（Claude Agent、Codex、Gemini CLI、Goose、Cursor CLI 等）及任意讲 ACP 的 agent；依赖外部 agent 二进制（如 claude-agent-acp、codex-acp 通过 npm 全局安装）。通过 acp.el 与 agent 通信，另有一批社区扩展包（会话管理、通知、队列等）。通过 MELPA 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 接入 26 个 agent 及任意兼容 ACP 的 agent
- 在 Emacs 原生缓冲区与按键绑定中运行 agent，无终端仿真
- 依赖 acp.el 处理 ACP 通信
- MELPA 包分发，配套多个社区扩展包

## 适用场景

- 在 Emacs 中运行 Claude Agent 或 Codex 等 coding agent
- 在熟悉的 Emacs 环境中管理多个 agent 会话
- 为支持 ACP 的 agent 提供统一的客户端界面

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: =agent-shell= brings your favorite AI agents to [[https://www.gnu.org/software/emacs/][Emacs]], keeping you at home
> L22: Works with 26 agents today, and any other that speaks ACP:
> L87: =agent-shell= relies on [[https://github.com/xenodium/acp.el][acp.el]] to communicate with agents via ACP ([[https:

## 星数曲线

```mermaid
xychart-beta
    title "xenodium/agent-shell 星数(近 24 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2087 --> 2189
    line [2095, 2100, 2106, 2111, 2112, 2116, 2121, 2126, 2131, 2133, 2134, 2136, 2138, 2142, 2144, 2146, 2149, 2156, 2161, 2164, 2168, 2175, 2176, 2181]
```

2026-11-23 2,095 → 2026-12-22 2,181（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `6bb83b667f34` · [字段定义](../../DATASET.md)*
