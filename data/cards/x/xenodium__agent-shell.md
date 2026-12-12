# xenodium/agent-shell

⭐ 2,146 · Emacs Lisp · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**在 Emacs 中运行 AI 编码 agent 的客户端，基于 ACP 协议**

agent-shell 是一个 Emacs 包（MELPA 上分发），把支持 ACP（Agent Client Protocol）的 AI agent 接入 Emacs：用户在熟悉的 Emacs buffer 与按键绑定中与 Claude Agent、Codex、Gemini CLI 等 26 个 agent 交互，不依赖终端模拟。底层依赖作者自己的 acp.el 与 agent 通信。各 agent 需单独安装并放入 PATH（如 claude-agent-acp、codex-acp 通过 npm 全局安装），并自行配置订阅/API 账号；README 主要内容为兼容 agent 清单、周边扩展包与博客/视频资源。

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

- 通过 ACP 协议接入 26 个 agent，及任何讲 ACP 的其他 agent
- 在 Emacs 原生 buffer 与按键绑定中运行，无终端模拟
- 提供 30 余个社区扩展包（通知、会话管理、多 agent 协作等）
- 依赖 acp.el 处理与 agent 的 ACP 通信

## 适用场景

- 在 Emacs 里直接与 Claude Agent 或 Codex 等编码 agent 对话协作
- 用统一的界面管理多个不同的 AI agent 会话
- 通过 Org Babel 或 org-roam 集成把 agent 会话纳入 Emacs 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: =agent-shell= brings your favorite AI agents to [[https://www.gnu.org/software/emacs/][Emacs]], keeping you at home
> L22: Works with 26 agents today, and any other that speaks ACP:
> L86: =agent-shell= relies on [[https://github.com/xenodium/acp.el][acp.el]] to communicate with agents via ACP ([[https:

## 星数曲线

```mermaid
xychart-beta
    title "xenodium/agent-shell 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2045 --> 2153
    line [2054, 2055, 2058, 2061, 2067, 2072, 2079, 2088, 2093, 2095, 2100, 2106, 2111, 2112, 2116, 2121, 2126, 2131, 2133, 2134, 2136, 2138, 2142, 2144]
```

2026-11-13 2,054 → 2026-12-12 2,144（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `99ec2eb1e701` · [字段定义](../../DATASET.md)*
