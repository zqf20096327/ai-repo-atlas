# xenodium/agent-shell

⭐ 2,175 · Emacs Lisp · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**在 Emacs 中运行 AI coding agent 的 ACP 客户端**

基于 Agent Client Protocol（ACP）的 Emacs 包：将外部 AI 编码代理接入 Emacs 原生 buffer 与键绑定，避免终端模拟。声明支持 26 个讲 ACP 的代理（Claude Agent、Codex、Gemini CLI、Goose 等）及任意 ACP 兼容代理，依赖同作者的 acp.el 做协议通信。通过 MELPA 分发，外部代理（如 claude-agent-acp、codex-acp）需单独用 npm 全局安装。提供多部 YouTube 演示视频，并维护由多包构成的扩展生态。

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

- 通过 ACP 协议接入 26 个 AI 编码代理及任意 ACP 兼容代理
- 在 Emacs 原生 buffer 与键绑定中运行，不使用终端模拟
- 依赖 acp.el 处理代理通信，MELPA 包形式安装
- 周边约 30 个扩展包（会话管理、通知、工作区、工作流等）

## 适用场景

- 在 Emacs 里不切终端地使用 Claude Agent / Codex 等 coding agent
- 在熟悉的多会话 buffer 工作流中管理多个 agent 会话
- 接入自定义的 ACP 兼容代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: =agent-shell= brings your favorite AI agents to [[https://www.gnu.org/software/emacs/][Emacs]], keeping you at home
> L22: Works with 26 agents today, and any other that speaks ACP:
> L87: =agent-shell= relies on [[https://github.com/xenodium/acp.el][acp.el]] to communicate with agents via ACP ([[https:

## 星数曲线

```mermaid
xychart-beta
    title "xenodium/agent-shell 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2071 --> 2176
    line [2079, 2088, 2093, 2095, 2100, 2106, 2111, 2112, 2116, 2121, 2126, 2131, 2133, 2134, 2136, 2138, 2142, 2144, 2146, 2149, 2156, 2161, 2164, 2168, 2168]
```

2026-11-20 2,079 → 2026-12-19 2,168（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3f4461cab60c` · [字段定义](../../DATASET.md)*
