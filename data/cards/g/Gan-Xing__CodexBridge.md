# Gan-Xing/CodexBridge

⭐ 479 · TypeScript · 推送 2026-12-25 · [GitHub](https://github.com/Gan-Xing/CodexBridge) · [官网](https://github.com/Gan-Xing/CodexBridge#readme) · 个人维护 · 中文 README

**把微信接入 Codex 引擎的桥接网关：在聊天里运行编码任务**

CodexBridge 以 Codex app-server 为共享执行引擎，将微信作为适配层接入，提供约 40 个聊天斜杠命令：线程切换与恢复、模型/供应商切换、Codex Cloud 会话登录与续聊、定时自动化任务、日志/待办/提醒/笔记的自然语言记录管理、文件上传归档、代码评审与审批。通过本地 OpenAI 兼容 Responses 适配器接入 DeepSeek、MiniMax、Qwen 等非 OpenAI 供应商；codex-gateway 等包当前处于暂停状态。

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

- 微信斜杠命令面：线程、模型切换、审批、自动化、助手记录等约 40 个命令
- 本地 OpenAI 兼容 Responses 适配器：SSE 流翻译、工具调用修复、能力目录
- 支持 Codex Cloud 线程在微信中列出、打开与续聊（需 codex exec --cloud）
- 自然语言助手记录管理：创建/更新草稿确认流程与文件归档

## 适用场景

- 在微信里远程驱动 Codex 完成编码、评审与计划任务
- 定时自动化：定时检查系统状态或推送内容回微信
- 把日志、待办、提醒、笔记用自然语言交给 AI 管理

## 场景标签

`聊天机器人` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: CodexBridge is a Codex-centered gateway for connecting multiple chat platforms to one shared Codex engine, while swi
> L12: - Core rule: platforms are adapters, Codex stays the execution engine, and Codex thread state stays the source of t
> L48: - Codex profile loader and initial Codex app-server client/plugin path for shared thread execution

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `43ccf7886b08` · [字段定义](../../DATASET.md)*
