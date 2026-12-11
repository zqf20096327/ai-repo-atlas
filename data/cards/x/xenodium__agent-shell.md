# xenodium/agent-shell

⭐ 2,142 · Emacs Lisp · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**让 Emacs 用户在原生 buffer 中使用多种 AI 编码 agent 的客户端**

基于 ACP（Agent Client Protocol）的 Emacs 包（经 MELPA 分发），把外部 AI coding agent 接入 Emacs 原生 buffer 与按键绑定，不依赖终端模拟；依赖同作者的 acp.el 与 agent 通信。当前列出兼容 26 个 agent 及任何支持 ACP 的 agent。Claude Agent、Codex 等需先全局 npm 安装对应 ACP 适配器并保证在 PATH 中；生态含 30+ 第三方扩展包（通知、会话管理、多 agent 协作等）。作者以 GitHub Sponsors 寻求资助。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 26 个 agent 及任何支持 ACP 的 agent（L22-L49 清单）
- 在 Emacs 原生 buffer 与绑定中交互，无终端模拟
- 依赖 acp.el 经 Agent Client Protocol 通信
- 周边 30+ 扩展包：通知、队列、多 agent 协调、org 集成等

## 适用场景

- 在 Emacs 内与 Claude Agent、Codex、Gemini CLI 等编码 agent 会话
- 统一接入多种 agent 而不离开编辑器环境
- 通过 Org Babel / org-roam 扩展集成 agent 工作流

## 场景标签

`编码 Agent` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: =agent-shell= brings your favorite AI agents to [[https://www.gnu.org/software/emacs/][Emacs]], keeping you at home
> L86: =agent-shell= relies on [[https://github.com/xenodium/acp.el][acp.el]] to communicate with agents via ACP ([[https:
> L146: npm install -g @agentclientprotocol/claude-agent-acp

## 星数曲线

```mermaid
xychart-beta
    title "xenodium/agent-shell 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2042 --> 2151
    line [2051, 2054, 2055, 2058, 2061, 2067, 2072, 2079, 2088, 2093, 2095, 2100, 2106, 2111, 2112, 2116, 2121, 2126, 2131, 2133, 2134, 2136, 2138, 2142, 2142]
```

2026-11-12 2,051 → 2026-12-11 2,142（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `ab19638f64c2` · [字段定义](../../DATASET.md)*
