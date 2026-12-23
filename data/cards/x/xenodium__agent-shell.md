# xenodium/agent-shell

⭐ 2,182 · Emacs Lisp · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/xenodium/agent-shell) · [官网](https://xenodium.com) · 个人维护

**给 Emacs 用户在编辑器内使用 AI 编码 agent 的 ACP 客户端**

一个 Emacs 包，通过 Agent Client Protocol（ACP）在 Emacs 缓冲区内连接和运行外部 AI agent，保留用户熟悉的 buffer 与按键绑定，不使用终端模拟。当前声明兼容 26 个支持 ACP 的 agent（含 Claude Agent、Codex、Gemini CLI、Goose 等）及任何说 ACP 的 agent。依赖同作者的 acp.el 与各 agent 的 ACP 适配器（如 claude-agent-acp、codex-acp，需 npm 全局安装并放入 PATH）。通过 MELPA 分发，作者接受 GitHub Sponsors 赞助。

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

- 通过 ACP 协议接入 26 个 agent 及任意 ACP 兼容 agent
- 在 Emacs 原生 buffer 中交互，不依赖终端模拟
- 依赖 acp.el 处理与 agent 的 ACP 通信
- 有约 30 个第三方扩展包（侧栏、通知、工作区、多 agent 协同等）

## 适用场景

- 在 Emacs 里直接与 Claude Agent、Codex、Gemini CLI 等 agent 对话
- 统一入口管理多个 ACP 兼容编码 agent 会话
- 结合 Org Babel/Tramp 等 Emacs 能力构建 agent 工作流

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
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2087 --> 2190
    line [2095, 2100, 2106, 2111, 2112, 2116, 2121, 2126, 2131, 2133, 2134, 2136, 2138, 2142, 2144, 2146, 2149, 2156, 2161, 2164, 2168, 2175, 2176, 2181, 2182]
```

2026-11-24 2,095 → 2026-12-23 2,182（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `005cb924faa4` · [字段定义](../../DATASET.md)*
