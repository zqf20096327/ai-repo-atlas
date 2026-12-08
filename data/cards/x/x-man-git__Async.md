# x-man-git/Async

⭐ 474 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/x-man-git/Async) · 个人维护 · 中文 README

**面向开发者的 agent 优先桌面 AI 编码工作区**

基于 Electron + React 从零构建的 AI 编码桌面应用，非 VS Code fork，不提供 Monaco 编辑模式，以 Think→Plan→Execute→Observe 的 agent 循环为中心。提供 Agent/Plan/Ask/Debug 四种模式、多 agent 团队协作（Lead/执行/评审）、内置工具（Shell、Grep、浏览器自动化、LSP、MCP、文件索引）、Git 集成与共享终端。BYOK 接入 Anthropic/OpenAI/Gemini 及任意 OpenAI 兼容端点，本地持久化线程、设置与计划，支持 Telegram/Slack/Discord/飞书 作为宿主运行 agent。需 Node.js ≥18 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 优先循环：多轮工具执行流式参数卡片与敏感操作审批门
- 多 agent 团队模式：Lead 规划、专家执行、评审者验证
- BYOK 多模型：Anthropic/OpenAI/Gemini 与 Ollama/vLLM 等 OpenAI 兼容端点
- IM bot 桥接：Telegram/Slack/Discord/飞书复用同一 agent 运行时

## 适用场景

- 让 agent 自主执行多轮代码修改并逐步审批
- 通过 Plan 模式先审阅计划再执行任务
- 在 Telegram/飞书 等聊天工具里远程驱动编码 agent
- 本地优先管理线程、计划与 Git 提交流程

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: Async is an **AI-native agent workspace** built from scratch on Electron + React. It is not a VS Code fork — the sh
> L21: The central idea is simple: **the agent is the center of gravity**, not a chat panel bolted onto the side of an edi
> L30: - **Multi-model, multi-provider** — Anthropic, OpenAI, Gemini, plus any OpenAI-compatible endpoint (Ollama, vLLM, s

## 星数曲线

```mermaid
xychart-beta
    title "x-man-git/Async 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 473 --> 477
    line [475, 476, 475, 474, 474]
```

2026-11-08 475 → 2026-12-08 474（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `578950fce7e1` · [字段定义](../../DATASET.md)*
