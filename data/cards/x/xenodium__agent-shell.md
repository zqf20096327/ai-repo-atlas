# xenodium/agent-shell

⭐ 2,116 · Emacs Lisp · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**在 Emacs 中运行 AI coding agent 的 ACP 客户端**

agent-shell 是一个 Emacs 包（MELPA 发布），通过 Agent Client Protocol（ACP）在 Emacs 缓冲区中接入 AI coding agent，复用 Emacs 原有 buffer 与键绑定，不依赖终端模拟。README 列出当前支持 25 个 agent（Claude Agent、Codex、Gemini CLI、Goose、Cursor 等）及任意支持 ACP 的 agent。各 agent 需另行安装对应 CLI/适配器并置于 PATH，如 claude-agent-acp、codex-acp、goose、grok 等。依赖同作者的 acp.el 进行 ACP 通信，社区有二十余个扩展包。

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

- 通过 ACP 协议接入 25 个 agent 及任意兼容 ACP 的 agent
- 在 Emacs 原生 buffer 与键绑定中运行，无终端模拟
- 依赖 acp.el 与 agent 通信
- 社区提供 20+ 扩展包（Docker 沙箱、通知、多 agent 协调等）

## 适用场景

- 在 Emacs 工作流中直接与 Claude Agent、Codex 等 coding agent 交互
- 统一界面管理多个 AI agent 会话
- 通过 Org Babel 或 org-mode 扩展将 agent 会话纳入 Emacs 文档流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: =agent-shell= brings your favorite AI agents to [[https://www.gnu.org/software/emacs/][Emacs]], keeping you at home
> L22: Works with 25 agents today, and any other that speaks ACP:
> L85: =agent-shell= relies on [[https://github.com/xenodium/acp.el][acp.el]] to communicate with agents via ACP ([[https:

## 星数曲线

```mermaid
xychart-beta
    title "xenodium/agent-shell 星数(近 26 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1976 --> 2128
    line [1999, 2000, 2008, 2016, 2021, 2022, 1988, 2042, 2046, 2048, 2051, 2054, 2055, 2058, 2061, 2067, 2072, 2079, 2088, 2093, 2095, 2100, 2106, 2111, 2112, 2116]
```

2026-10-28 1,999 → 2026-11-30 2,116（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d2855f993900` · [字段定义](../../DATASET.md)*
