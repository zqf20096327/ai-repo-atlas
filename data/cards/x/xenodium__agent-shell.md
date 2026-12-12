# xenodium/agent-shell

⭐ 2,144 · Emacs Lisp · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**把 AI 编码 agent 接入 Emacs 的 shell 客户端，基于 ACP 协议**

一个 Emacs 包（MELPA 发布），通过 Agent Client Protocol（ACP）在 Emacs 原生 buffer 中运行外部 AI 编码 agent，复用用户既有的 Emacs 快捷键与工作流，不依赖终端模拟。当前声明可配合 26 个支持 ACP 的 agent 使用，依赖 acp.el 进行协议通信；使用 Claude Agent、Codex 等 agent 需另行通过 npm 全局安装对应的 ACP 适配器并加入 PATH，Gemini CLI 需支持 --experimental-acp 标志的版本。作者通过 GitHub Sponsors 寻求资助维护。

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

- 基于 ACP（Agent Client Protocol）与外部 agent 通信，依赖 acp.el
- 声明可配合 26 个 agent 使用（Claude Agent、Codex、Gemini CLI、Goose 等）
- 在 Emacs 原生 buffer 中运行，复用既有快捷键，无终端模拟
- MELPA 包发布，作者博客持续记录版本更新

## 适用场景

- 在 Emacs 内直接与 Claude Agent / Codex 等 AI 编码 agent 对话协作
- 在熟悉的 Emacs buffer 与快捷键中管理多个 agent 会话
- 配合社区扩展（org 转写、会话队列、代码评审界面等）搭建 agent 工作流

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `4e75cac4baa0` · [字段定义](../../DATASET.md)*
