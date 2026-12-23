# walidboulanouar/freefall

⭐ 40,056 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/walidboulanouar/freefall) · [官网](freefall.run) · 个人维护

**macOS/Win/Linux 语音+屏幕操作 agent，任意模型驱动**

一个语音与屏幕 agent 桌面应用：流式采集屏幕画面与语音，规划模型逐行生成点击/输入/滚动等命令，边说话边执行；快速问题交给轻量决策模型，规划走大模型。命令经安全门与执行器落地，Esc 两次全停，接触键鼠即暂停。支持 OpenAI/Anthropic/Gemini/OpenRouter 或本地模型，适配器为纯 HTTP 客户端无 SDK 依赖。提供原生 App、Python CLI、MCP server 与本地 WebSocket brain。Mac 需 Apple silicon，Intel 不支持；Windows/Linux 处于 preview。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音+屏幕双输入，规划模型逐行输出命令并即时执行
- 本地命令语法约 1ms 执行，无需模型调用与 key
- 支持本地 Whisper 转写，语音可不出本机
- 提供 MCP server 供 Claude Code/Codex/Cursor 等代理调用

## 适用场景

- 用说话的方式让电脑帮忙点击、输入、打开应用
- 本地运行 Ollama 等模型，避免屏幕画面上传云端
- 让 Claude Code 等编码代理通过 MCP 观察屏幕并发起任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any 
> L120: - **Native macOS app.** A menu-bar app with push to talk (hold the talk shortcut, ⌃Space by default), an on-screen
> L122: - **Any model.** One `vendor:model` string picks the planner: OpenAI, Anthropic, Gemini, OpenRouter, Ollama, LM St

## 星数曲线

```mermaid
xychart-beta
    title "walidboulanouar/freefall 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 43903
    line [1577, 10540, 24865, 29952, 33274, 35725, 38434, 40056]
```

2026-12-16 1,577 → 2026-12-23 40,056（+38,479）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9ea3c7b37f30` · [字段定义](../../DATASET.md)*
