# Blackman99/deskfolk

⭐ 110 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Blackman99/deskfolk) · [官网](https://blackman99.github.io/deskfolk/) · 个人维护 · 中文 README

**开源多 Agent 桌面应用：托管 Codex/Claude 等完成长任务**

一个 local-first 的桌面端多 Agent 应用（Rust + Svelte，Bun 构建），用户把多步骤任务交给名为 Bot 的 Agent 执行：任务拆为票据、跨目录工作前需用户确认、支持随时停止与续跑、交付前自动检查与 Reviewer 审查。文件按任务/票据归档，可在应用内播放、阅读与批注；会话可在本机已登录的 Claude Code、Codex、Grok、OpenCode、Antigravity、ZCode 或任意 ACP Agent 上运行，无需 API key，也可接入 OpenAI/Anthropic 兼容端点或本机 Ollama、LM Studio、llama.cpp。平台为 macOS 及 Windows/Linux 预览版，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需 API key，复用本机已登录的 Claude Code/Codex/Grok/ACP Agent
- 票据式任务编排：权限模式控制、停止即停、交付前检查与 Reviewer 佐证
- 文件按 job/ticket 归档，任务地图逐步回放工作路径
- 接入 OpenAI/Anthropic 兼容端点及本机 Ollama/LM Studio/llama.cpp

## 适用场景

- 把多天的长任务交给 Bot 执行，回来看结果
- 在应用里继续终端中已开始的 Claude Code/Codex 会话
- 用本机 Ollama/LM Studio 配置的模型端点运行 Bot

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13:  No API key needed: pick the Claude Code, Codex, Grok, OpenCode, Antigravity or ZCode you have signed in on this co
> L22:  Platform: macOS, Windows (preview), Linux (preview)

## 星数曲线

```mermaid
xychart-beta
    title "Blackman99/deskfolk 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 91 --> 111
    line [92, 93, 95, 97, 99, 100, 101, 103, 104, 105, 106, 105, 106, 108, 109, 110, 110]
```

2026-11-19 92 → 2026-12-18 110（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c6e75f83c43a` · [字段定义](../../DATASET.md)*
