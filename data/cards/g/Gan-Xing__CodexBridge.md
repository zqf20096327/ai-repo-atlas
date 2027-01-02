# Gan-Xing/CodexBridge

⭐ 483 · TypeScript · 推送 2026-12-26 · [GitHub](https://github.com/Gan-Xing/CodexBridge) · [官网](https://github.com/Gan-Xing/CodexBridge#readme) · 个人维护 · 中文 README

**把微信接入共享 Codex 引擎的桥接网关**

CodexBridge 将多个聊天平台连接到一个共享的 Codex 引擎，当前交付目标为微信 + Codex。平台作为适配器，Codex 作为执行引擎，线程状态为唯一事实来源。实现包括 40 余个微信斜杠命令（steer/answer/threads/automation 等）、审批流程、Codex Cloud 会话管理、语音转录、定时任务、日志/待办/提醒/笔记等助手记录，以及面向非 OpenAI 提供商的 OpenAI 兼容 Responses 适配器。核心部分为 TypeScript 项目，使用 npm 运行检查命令；codex-gateway 与 mission-control 两个包已暂停开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40 余个微信斜杠命令控制本地 Codex 回合，支持 /allow /deny 审批
- Codex Cloud 会话：列出/打开/新建云线程，截图提交（最多 4 张 PNG/JPEG）
- /automation 定时后台任务，结果回传微信；/as 自然语言管理日志/待办/提醒/笔记
- OpenAI 兼容 Responses 适配器接入非 OpenAI Chat Completions 提供商，含 SSE 流翻译与工具调用修复

## 适用场景

- 在微信中远程驱动本地 Codex 执行开发任务并中途补充指令
- 通过微信管理 Codex Cloud 线程与截图任务
- 定时自动化任务结果推送到微信
- 用自然语言在微信中记录日志、待办与提醒

## 场景标签

`聊天机器人` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: CodexBridge is a Codex-centered gateway for connecting multiple chat platforms to one shared Codex engine, while swi
> L12: - Core rule: platforms are adapters, Codex stays the execution engine, and Codex thread state stays the source of t
> L49: - Codex profile loader and initial Codex app-server client/plugin path for shared thread execution

## 星数曲线

```mermaid
xychart-beta
    title "Gan-Xing/CodexBridge 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 471 --> 483
    line [472, 474, 475, 476, 477, 476, 477, 478, 480, 479, 482, 482]
```

2026-12-03 472 → 2027-01-02 482（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4588e4bb0c0f` · [字段定义](../../DATASET.md)*
