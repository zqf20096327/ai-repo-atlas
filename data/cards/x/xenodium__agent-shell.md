# xenodium/agent-shell

⭐ 2,219 · Emacs Lisp · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**在 Emacs 中运行 27 种 AI 编码 agent 的客户端**

基于 Agent Client Protocol（ACP）的 Emacs 包：把支持 ACP 的 AI agent（Claude Agent、Codex、Gemini CLI、Goose 等 27 个）接入 Emacs 缓冲区，沿用既有按键绑定，不经过终端模拟。通过作者维护的 acp.el 与 agent 通信，经 MELPA 分发。运行各 agent 需在其外部安装对应 CLI/适配器（如全局 npm 安装 claude-agent-acp、codex-acp），部分需要订阅登录。另有 skills、通知、会话管理等 20 余个第三方扩展包。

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

- 通过 ACP 协议接入 27 个 AI agent
- 原生 Emacs 缓冲区与按键绑定，无终端模拟
- 依赖 acp.el 处理与 agent 的通信
- 提供 20 余个社区扩展包生态

## 适用场景

- 在 Emacs 内直接与 Claude Agent、Codex 等 agent 会话
- 统一界面管理多个 agent 编码会话
- 结合 Org Babel 或 org-mode 记录 agent 会话过程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: =agent-shell= brings your favorite AI agents to [[https://www.gnu.org/software/emacs/][Emacs]], keeping you at home
> L22: Works with 27 agents today, and any other that speaks ACP:
> L88: =agent-shell= relies on [[https://github.com/xenodium/acp.el][acp.el]] to communicate with agents via ACP ([[https:

## 星数曲线

```mermaid
xychart-beta
    title "xenodium/agent-shell 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2117 --> 2228
    line [2126, 2131, 2133, 2134, 2136, 2138, 2142, 2144, 2146, 2149, 2156, 2161, 2164, 2168, 2175, 2176, 2181, 2182, 2185, 2187, 2189, 2191, 2194, 2207, 2212, 2219]
```

2026-12-03 2,126 → 2027-01-01 2,219（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `4b8584a3b3cd` · [字段定义](../../DATASET.md)*
