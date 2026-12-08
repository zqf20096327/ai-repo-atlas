# tdotlab/chelus

⭐ 3 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/tdotlab/chelus) · [官网](http://chelus.clankclub.site/) · 个人维护

**在旧手机 Termux 上纯 Python 运行的 32 位 AI agent**

面向受限硬件的持久 AI agent：核心 agent 循环、工具、会话历史、记忆、技能、定时任务与 Telegram 桥接全部在手机上运行，仅依赖 Python 标准库（无 pip 依赖），模型推理通过 DeepSeek 或任意 OpenAI 兼容 API 远程完成。支持文件读写、shell 命令、网页抓取与搜索等工具，风险操作需聊天审批；定时任务可按多种格式调度并以 Telegram 消息回复。通过 git clone 在 Termux 中安装，实验性本地模式经 llama.cpp 在手机上运行小模型。背景运行不受 Android 系统保证，后台可靠性声明未经验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 循环/工具/记忆/定时任务/Telegram 桥接仅用 Python 标准库，无 pip 依赖
- 默认经 DeepSeek 或任意 OpenAI 兼容 API 远程推理，实验性本地模式走 llama.cpp
- 定时任务支持自然语言/cron/时间戳调度，回复经 Telegram 消息送达
- 风险操作审批卡机制，访客会话隔离且禁用风险工具

## 适用场景

- 在旧 Android 手机上长期运行一个可远程对话的 AI agent
- 通过 Telegram 给手机发消息设置提醒和定时任务
- 在无法安装常规 agent 依赖栈的低配设备上跑 agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: The core agent loop, tools, conversation history, memory, notes, skills, scheduled jobs and Telegram bridge run **on
> L20: - An API key for model inference: DeepSeek by default, or any OpenAI-compatible API (see Configuration). The experi

## 星数曲线

```mermaid
xychart-beta
    title "tdotlab/chelus 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9bd9527882e2` · [字段定义](../../DATASET.md)*
