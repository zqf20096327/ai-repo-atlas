# xenodium/agent-shell

⭐ 2,189 · Emacs Lisp · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**在 Emacs 中以原生缓冲区运行 26 种 ACP AI 编码代理**

一个 Emacs 包（MELPA 发布），通过 Agent Client Protocol（ACP）把多种 AI 编码代理接入 Emacs，用户在熟悉的 Emacs 缓冲区与键绑定中使用代理，不依赖终端模拟。README 列出 26 个可配合使用的代理（Claude Agent、Codex、Gemini CLI、Cursor、Goose 等），任何支持 ACP 的代理均可接入；依赖同作者的 acp.el 进行 ACP 通信。使用各代理需单独安装对应 CLI/适配器（如 claude-agent-acp、codex-acp），社区有约 30 个扩展包。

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

- 通过 ACP 协议接入代理，支持 26 个代理及任何 ACP 兼容代理
- 以 Emacs 原生缓冲区与键绑定交互，不使用终端模拟
- 依赖 acp.el 实现 ACP 通信，MELPA 包分发
- 社区扩展生态：通知、书签、多代理协调、Org 集成等约 30 个包

## 适用场景

- 在 Emacs 工作流中直接与 Claude Agent、Codex 等编码代理对话
- 统一入口管理多个不同厂商的 AI 编码代理会话
- 结合 Org-mode 记录和整理代理会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: =agent-shell= brings your favorite AI agents to [[https://www.gnu.org/software/emacs/][Emacs]], keeping you at home
> L22: Works with 26 agents today, and any other that speaks ACP:
> L87: =agent-shell= relies on [[https://github.com/xenodium/acp.el][acp.el]] to communicate with agents via ACP ([[https:

## 星数曲线

```mermaid
xychart-beta
    title "xenodium/agent-shell 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2098 --> 2197
    line [2106, 2111, 2112, 2116, 2121, 2126, 2131, 2133, 2134, 2136, 2138, 2142, 2144, 2146, 2149, 2156, 2161, 2164, 2168, 2175, 2176, 2181, 2182, 2185, 2187, 2189]
```

2026-11-27 2,106 → 2026-12-26 2,189（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c0ab686427d3` · [字段定义](../../DATASET.md)*
