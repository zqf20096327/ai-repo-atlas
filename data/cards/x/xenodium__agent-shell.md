# xenodium/agent-shell

⭐ 2,126 · Emacs Lisp · GPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**在 Emacs 中接入 25 个 AI 编码 agent 的 ACP 客户端**

一个 Emacs 包（经 MELPA 分发），通过 Agent Client Protocol（ACP）在 Emacs 缓冲区内与 AI agent 会话，复用 Emacs 原生 buffer 与键位绑定，不使用终端模拟。当前列明支持 25 个 agent（Claude Agent、Codex、Gemini CLI、Goose、Cursor 等）及任何实现 ACP 的 agent；依赖配套包 acp.el 通信，各 agent 需在其外部安装对应 CLI 或 ACP 适配器并置于 PATH。围绕它已形成约 30 个第三方扩展包（通知、会话管理、Org 集成等）。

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

- 通过 ACP 协议接入 25 个 agent，兼容任何实现 ACP 的 agent
- 使用 Emacs 原生缓冲区与键位绑定，不依赖终端模拟
- 依赖 acp.el 与 agent 通信，提供外部依赖安装指引
- 拥有约 30 个第三方扩展包生态（sidebar、queue、workspace 等）

## 适用场景

- 在 Emacs 中直接与 Claude Agent、Codex 等编码 agent 对话协作
- 在熟悉的 Emacs 环境里统一管理多个 agent 会话
- 接入任何实现了 ACP 协议的自选 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: =agent-shell= brings your favorite AI agents to [[https://www.gnu.org/software/emacs/][Emacs]], keeping you at home
> L22: Works with 25 agents today, and any other that speaks ACP:
> L85: =agent-shell= relies on [[https://github.com/xenodium/acp.el][acp.el]] to communicate with agents via ACP ([[https:

## 星数曲线

```mermaid
xychart-beta
    title "xenodium/agent-shell 星数(近 25 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 1975 --> 2139
    line [2016, 2021, 2022, 1988, 2042, 2046, 2048, 2051, 2054, 2055, 2058, 2061, 2067, 2072, 2079, 2088, 2093, 2095, 2100, 2106, 2111, 2112, 2116, 2121, 2126]
```

2026-10-31 2,016 → 2026-12-03 2,126（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `cab2ed4ea882` · [字段定义](../../DATASET.md)*
