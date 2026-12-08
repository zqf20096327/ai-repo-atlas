# xenodium/agent-shell

⭐ 2,138 · Emacs Lisp · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**Emacs 用户的 AI Agent 客户端：在 Emacs 缓冲区中运行多种编程 Agent**

基于 Agent Client Protocol（ACP）的 Emacs 包，将多种 AI 编程 Agent 集成到 Emacs 缓冲区中，保留原有 buffer 与键绑定，不依赖终端模拟。宣称支持 25 种 Agent（Claude Agent、Codex、Gemini CLI、Goose、OpenCode 等）以及任何实现 ACP 的 Agent。通过 acp.el 与 Agent 通信，另有十余个第三方扩展包提供会话管理、通知、代码审查等功能。使用需自行安装对应 Agent CLI 并使其可执行文件位于 PATH。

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

- 通过 ACP 协议在 Emacs 缓冲区中运行 AI Agent，无终端模拟
- 宣称兼容 25 种 Agent 及任何实现 ACP 的 Agent
- 依赖 acp.el 处理协议通信
- 生态含十余个社区扩展包（会话管理、通知、代码审查等）

## 适用场景

- 在 Emacs 中与 Claude Agent 或 Codex 等 Agent 对话完成编程任务
- 保留熟悉键绑定使用 AI 编程 Agent
- 通过社区扩展管理多个并行 Agent 会话

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L20: =agent-shell= brings your favorite AI agents to [[https://www.gnu.org/software/emacs/][Emacs]], keeping you at home
> L22: Works with 25 agents today, and any other that speaks ACP:
> L85: =agent-shell= relies on [[https://github.com/xenodium/acp.el][acp.el]] to communicate with agents via ACP ([[https:

## 星数曲线

```mermaid
xychart-beta
    title "xenodium/agent-shell 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2033 --> 2145
    line [2042, 2046, 2048, 2051, 2054, 2055, 2058, 2061, 2067, 2072, 2079, 2088, 2093, 2095, 2100, 2106, 2111, 2112, 2116, 2121, 2126, 2131, 2133, 2134, 2136, 2136]
```

2026-11-08 2,042 → 2026-12-08 2,136（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `d25c63df79a2` · [字段定义](../../DATASET.md)*
