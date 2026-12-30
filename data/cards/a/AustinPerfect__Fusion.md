# AustinPerfect/Fusion

⭐ 3 · Svelte · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/AustinPerfect/Fusion) · 个人维护 · 中文 README

**macOS 本地多模型 AI 编码工作台：统一编排多个 CLI agent**

面向 macOS 的本地多模型 AI 编码工作台，在单一原生窗口中编排 Codex、Antigravity (Gemini)、DeepSeek 及 17 个 ACP agent。通过读取本地 Codex 与 Gemini 配额实现任务路由，将轻量任务分流到低成本模型；支持线程内多模型协作与双模型评审、Codex turn/steer 中途干预、与各 CLI 桌面端的双向同步。提供 DMG 安装包（macOS 14+ Apple Silicon），也可从源码运行（需 Node.js 22.15+）。本地运行，无需额外 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单窗口多模型协作：Codex、Gemini、DeepSeek 在同一线程分工并汇报
- 读取本地配额的智能路由，轻量任务自动分流到低成本模型
- 接入 17 个 ACP runner（Claude Code、GitHub Copilot、OpenCode、Kimi、Qwen 等）
- 内置预览浏览器与双语 UI（英文/简体中文）

## 适用场景

- 在多个已付费的 AI CLI 订阅间合理分配任务与配额
- 让多个模型在同一线程协作完成编码子任务并相互评审
- 统一管理多个 AI CLI 的会话历史与工作区项目

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6: *Orchestrate **Codex (GPT)**, **Antigravity (Gemini)**, **DeepSeek**, and **17 ACP Agents** in one native window — w
> L47: - Reads local quota read-only via **Codex App Server** (`account/rateLimits/read`) and **Antigravity CLI** (`agy us
> L84: |**17 ACP Runners**|`claude-agent-acp`, `copilot`, `opencode`, `kimi`, `qwen`, etc.|Connected via Agent Client Prot

## 星数曲线

```mermaid
xychart-beta
    title "AustinPerfect/Fusion 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `11de7ceb70e6` · [字段定义](../../DATASET.md)*
