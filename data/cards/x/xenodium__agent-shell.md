# xenodium/agent-shell

⭐ 2,136 · Emacs Lisp · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**在 Emacs 中通过 ACP 接入 25 个 AI 编码代理的客户端**

面向 Emacs 用户的 AI 代理客户端：借助 Agent Client Protocol（ACP）在 Emacs 原生 buffer 中运行外部 AI 编码代理，保留既有按键绑定且不依赖终端模拟。当前列出 25 个兼容代理（Claude Agent、Codex、Gemini CLI、Goose、Qwen Code 等），任何实现 ACP 的代理均可接入。安装方式为 MELPA 包，部分代理需先通过 npm 等方式安装对应 ACP 适配器并置于 PATH。作者为个人维护者，通过 GitHub Sponsors 寻求资助。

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

- 通过 ACP 协议接入 25 个已列出代理及任何 ACP 兼容代理
- 在 Emacs 原生 buffer 与按键绑定中运行代理，无终端模拟
- 发布于 MELPA 包仓库，依赖 acp.el 与代理通信
- 围绕该包已形成约 30 个第三方扩展包（侧栏、通知、工作流等）

## 适用场景

- 在 Emacs 工作流中调用 Claude Agent、Codex 等 AI 编码代理
- 在统一界面中切换使用多个 ACP 兼容代理
- 配合 org-mode 与扩展包管理代理会话与转录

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
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1974 --> 2150
    line [1988, 2042, 2046, 2048, 2051, 2054, 2055, 2058, 2061, 2067, 2072, 2079, 2088, 2093, 2095, 2100, 2106, 2111, 2112, 2116, 2121, 2126, 2131, 2133, 2134, 2136]
```

2026-11-07 1,988 → 2026-12-07 2,136（+148）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `30932c7e9dd0` · [字段定义](../../DATASET.md)*
