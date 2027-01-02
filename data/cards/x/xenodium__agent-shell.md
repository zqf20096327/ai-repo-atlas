# xenodium/agent-shell

⭐ 2,223 · Emacs Lisp · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**把 AI 编码 agent 接入 Emacs 缓冲区的客户端，基于 ACP 协议**

一个 Emacs 包（MELPA 分发），通过 Agent Client Protocol（ACP）与 27 个 AI 编码 agent 通信，让用户在 Emacs 的缓冲区和按键绑定中操作 agent，不依赖终端模拟。依赖 acp.el 完成与 agent 的通信；Claude Agent、Codex、Gemini CLI、Goose 等需按 README 在外部安装对应 ACP 适配器并保证可执行文件在 PATH 中。围绕它已形成 sidebar、队列、通知、多 agent 协作等第三方扩展包生态。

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

- 通过 ACP 协议接入 27 个 agent，兼容任何说 ACP 的 agent
- 在 Emacs 原生缓冲区与按键绑定中运行，无终端模拟
- 依赖 acp.el 与 agent 通信
- 拥有 20 余个第三方扩展包（侧边栏、队列、通知、多 agent 协调等）

## 适用场景

- 在 Emacs 内与 Claude Agent、Codex 等 agent 进行编码会话
- 统一管理多个不同厂商的 AI agent 会话
- 结合 emacs-skills、Org Babel 等扩展定制 agent 工作流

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
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2123 --> 2227
    line [2131, 2133, 2134, 2136, 2138, 2142, 2144, 2146, 2149, 2156, 2161, 2164, 2168, 2175, 2176, 2181, 2182, 2185, 2187, 2189, 2191, 2194, 2207, 2212, 2219, 2219]
```

2026-12-04 2,131 → 2027-01-02 2,219（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `0e2972a284c0` · [字段定义](../../DATASET.md)*
