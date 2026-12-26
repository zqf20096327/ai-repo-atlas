# Dodaios/Dodaios

⭐ 503 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Dodaios/Dodaios) · [官网](https://dodaios.ai) · 组织维护

**编排多个编程 agent 的本地桌面助手与 Agentic IDE**

面向开发者的开源桌面应用，位于编程工具之上的一层：用户以文本或语音描述任务，助手从对话记录中回顾项目决策，生成带文件路径与测试命令的任务简报，并行派发给 Claude Code、Codex、Cursor CLI 等 10 个编程 CLI，结果汇回同一聊天。内置 IDE 视图可查看线程、对比 diff、运行测试、Git worktree 隔离，支持多模型协作线程、委托运行的 diff 校验、离线语音识别与手机远程审批。数据本地存储，使用用户自有的订阅、API key 或 Ollama 本地模型。当前为 beta（v7.3.1），Windows 安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个提示派发 2–8 个编程 agent 的多模型 Team Thread，含互相评审与共享主计划
- 通过各 CLI 官方二进制驱动工具，保留原生技能、MCP 与登录态，线程中途可切换 provider
- 委托运行的 diff 校验：记录 commit、CLI 版本，扫描被削弱或删除的检查并获取 GitHub check 状态
- 可选离线语音识别（NVIDIA Parakeet）与手机 QR 码配对远程审批

## 适用场景

- 同时管理多个编程 agent 任务，免去手动复制粘贴提示词
- 在合并前核查 agent 实际改动是否弱化了测试
- 用本地 Ollama 模型在完全离线环境下运行开发工作流

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11:  Dodaios is your open-source personal AI agent for software development.
> L55: Dodaios sits one layer above your coding tools and keeps the full Agentic IDE right beside the chat.
> L68: |**Coding CLIs (10)**|Claude Code, OpenAI Codex, Cursor CLI, OpenCode, Kimi Code, GLM Coding Plan *(runs Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "Dodaios/Dodaios 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 448 --> 508
    line [453, 455, 459, 460, 462, 465, 469, 473, 475, 477, 480, 482, 483, 485, 488, 489, 491, 493, 495, 497, 498, 500, 501, 500, 503]
```

2026-11-24 453 → 2026-12-26 503（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1a7eb5652f04` · [字段定义](../../DATASET.md)*
