# Gan-Xing/CodexBridge

⭐ 479 · TypeScript · 推送 2026-12-25 · [GitHub](https://github.com/Gan-Xing/CodexBridge) · [官网](https://github.com/Gan-Xing/CodexBridge#readme) · 个人维护 · 中文 README

**把 Codex 引擎桥接到微信聊天的网关**

CodexBridge 以 Codex app-server 为执行引擎、聊天平台为适配器的桥接网关，首个交付目标是微信 + Codex。用户在微信私聊中通过斜杠命令管理线程切换、模型选择、Codex Cloud 登录、代码评审、计划模式与定时任务，并可用自然语言维护日志/待办/提醒/笔记等助手记录，状态以文件 JSON 持久化。内置 OpenAI 兼容 Responses 适配器，使 DeepSeek、MiniMax、Qwen、Kimi 等非 OpenAI 提供商可作为后端；依赖已安装的 Codex CLI，Cloud 功能需账号具备 Codex Cloud 权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 40+ 个微信斜杠命令：线程切换、模型选择、评审、审批、自动化等
- OpenAI 兼容 Responses 适配器，支持 DeepSeek/MiniMax/Qwen/Kimi/Gemini 等提供商
- 自然语言助手记录：日志/待办/提醒/笔记的创建与管理
- Codex Cloud 线程可在微信中列出、打开并继续对话

## 适用场景

- 在微信里远程驱动 Codex 执行编码任务与代码评审
- 定时自动执行后台任务并把结果推回微信
- 把待办、提醒、日志交给聊天中的 AI 助手记录管理

## 场景标签

`聊天机器人` `编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: CodexBridge is a Codex-centered gateway for connecting multiple chat platforms to one shared Codex engine, while swi
> L12: - Core rule: platforms are adapters, Codex stays the execution engine, and Codex thread state stays the source of t
> L51: - OpenAI-compatible Responses adapter for non-OpenAI Chat Completions providers, including compact fallback, SSE st

## 星数曲线

```mermaid
xychart-beta
    title "Gan-Xing/CodexBridge 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 470 --> 481
    line [471, 472, 474, 475, 476, 477, 476, 477, 478, 480, 479]
```

2026-11-27 471 → 2026-12-26 479（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `87787a1cf2a0` · [字段定义](../../DATASET.md)*
