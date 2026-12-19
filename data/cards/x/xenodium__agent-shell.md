# xenodium/agent-shell

⭐ 2,168 · Emacs Lisp · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**在 Emacs 中接入 26 种 ACP AI 编码代理的客户端**

一个 Emacs 包，通过 Agent Client Protocol（ACP）将多种 AI 编码代理接入 Emacs 环境，使用用户熟悉的 buffer 与键位绑定，不依赖终端模拟。当前声明兼容 26 种代理（Claude Agent、Codex、Gemini CLI、Goose、Qwen Code 等），并可与任何实现 ACP 的代理配合。依赖同作者的 acp.el 进行 ACP 通信；部分代理需先通过 npm 全局安装对应的 ACP 适配器。通过 MELPA 分发，另有约 30 个社区扩展包（侧边栏、通知、会话管理、Org 集成等）。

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

- 通过 ACP 协议接入 26 种 AI 编码代理，兼容任何实现 ACP 的代理
- 在 Emacs 原生 buffer 与键位绑定中运行代理，无需终端模拟
- 依赖 acp.el 处理 ACP 通信，拥有约 30 个社区扩展包生态

## 适用场景

- 在 Emacs 中直接与 Claude Agent、Codex、Gemini CLI 等编码代理交互
- 统一界面管理多种 AI 代理会话而不切换到外部终端
- 通过 Org Babel 在 literate 编程流程中执行代理任务

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L20: =agent-shell= brings your favorite AI agents to [[https://www.gnu.org/software/emacs/][Emacs]], keeping you at home
> L22: Works with 26 agents today, and any other that speaks ACP:
> L86: =agent-shell= relies on [[https://github.com/xenodium/acp.el][acp.el]] to communicate with agents via ACP ([[https:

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0ffd5c818c5e` · [字段定义](../../DATASET.md)*
