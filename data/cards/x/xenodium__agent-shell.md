# xenodium/agent-shell

⭐ 2,194 · Emacs Lisp · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**在 Emacs 中接入 AI 编码 agent 的 ACP 客户端**

一个 Emacs Lisp 包，通过 Agent Client Protocol（ACP）让用户在 Emacs 缓冲区内与 AI agent 交互，沿用既有 buffer 与键绑定，不依赖终端模拟。README 列出当日可用的 27 个 agent（Claude Agent、Codex、Gemini CLI、Goose、Qwen Code 等）及任何实现 ACP 的 agent。依赖同作者的 acp.el 通信层；部分 agent 需按说明全局 npm 安装对应 ACP 适配器并置于 PATH。包经 MELPA 分发，生态含 sidebar、书签、队列等约 30 个扩展包。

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

- 通过 ACP 协议在 Emacs 内运行 AI agent，无终端模拟
- 声明兼容 27 个 agent 及任何 ACP 实现
- MELPA 分发，依托 acp.el 通信库
- 围绕本包形成约 30 个第三方扩展包生态

## 适用场景

- 在 Emacs 原生缓冲区和键绑定下使用 Claude Agent、Codex 等 agent
- 统一入口管理多个 ACP agent 会话
- 配合 emacs-skills 等扩展定制 agent 工作流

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
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2109 --> 2201
    line [2116, 2121, 2126, 2131, 2133, 2134, 2136, 2138, 2142, 2144, 2146, 2149, 2156, 2161, 2164, 2168, 2175, 2176, 2181, 2182, 2185, 2187, 2189, 2191, 2194, 2194]
```

2026-11-30 2,116 → 2026-12-29 2,194（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d13ee4e9e895` · [字段定义](../../DATASET.md)*
