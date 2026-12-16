# xenodium/agent-shell

⭐ 2,164 · Emacs Lisp · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**在 Emacs 中以原生 buffer 运行 26 种 AI 编码 agent 的客户端**

基于 ACP（Agent Client Protocol）的 Emacs 客户端：让用户在 Emacs 原生 buffer 与按键绑定中与 26 种 AI agent（Claude Agent、Codex、Gemini CLI、Qwen Code 等）交互，不依赖终端模拟。自身通过依赖包 acp.el 与 agent 通信，各 agent 需另行安装并在 PATH 提供 ACP 适配器（如 npm 安装 claude-agent-acp）。经 MELPA 分发，由个人开发者 Álvaro Ramírez 维护，接受 GitHub Sponsors 资助。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 26 种 speaks-ACP 的 agent 及任意 ACP 兼容 agent
- 在 Emacs 原生 buffer 与按键绑定中运行，无终端模拟
- 依托 acp.el 实现 Agent Client Protocol 通信
- 拥有 20+ 个社区扩展包（通知、队列、工作区、代码审查等）

## 适用场景

- 在 Emacs 工作流中调用 Claude Agent、Codex 等 AI 编码 agent
- 在同一个编辑器里管理多个 agent 会话与项目
- 用 Org Babel/org-roam 集成 agent 会话记录与配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: =agent-shell= brings your favorite AI agents to [[https://www.gnu.org/software/emacs/][Emacs]], keeping you at home
> L22: Works with 26 agents today, and any other that speaks ACP:
> L86: =agent-shell= relies on [[https://github.com/xenodium/acp.el][acp.el]] to communicate with agents via ACP ([[https:

## 星数曲线

```mermaid
xychart-beta
    title "xenodium/agent-shell 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2051 --> 2171
    line [2061, 2067, 2072, 2079, 2088, 2093, 2095, 2100, 2106, 2111, 2112, 2116, 2121, 2126, 2131, 2133, 2134, 2136, 2138, 2142, 2144, 2146, 2149, 2156, 2161]
```

2026-11-17 2,061 → 2026-12-16 2,161（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `b910921facf5` · [字段定义](../../DATASET.md)*
