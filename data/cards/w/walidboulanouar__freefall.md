# walidboulanouar/freefall

⭐ 40,056 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/walidboulanouar/freefall) · [官网](freefall.run) · 个人维护

**macOS/Windows/Linux 语音+屏幕操作 agent，支持任意模型**

桌面 agent 应用：用户语音说出需求，应用流式截取屏幕变化帧与语音，交给规划模型生成逐条命令（click/type/scroll 等），经安全门后在本机执行；快速判断交由小模型处理。通过 `vendor:model` 字符串接入 OpenAI、Anthropic、Gemini、OpenRouter、Ollama、LM Studio、vLLM 或任何 OpenAI 兼容服务器，适配层为轻量 HTTP 客户端。提供菜单栏应用（⌃Space 按住说话）、Python CLI、本地 WebSocket brain 服务和 MCP server。含 dry-run 模式、本地 Whisper 语音转写、离线 Demo 模型。默认行为仅在前发/删除/付款前询问。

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

- 语音+屏幕流输入，规划模型逐行生成命令并随流执行
- 支持 OpenAI/Anthropic/Gemini/OpenRouter/Ollama/LM Studio/vLLM 及 OpenAI 兼容服务器
- 本地能力：本地 Whisper 语音转写、无网络的语音回复、fake:demo 离线模型
- 提供 MCP server 与本地 WebSocket brain server

## 适用场景

- 语音指挥 agent 在桌面上完成点击、输入、滚动等操作
- 接入本地 Ollama/LM Studio 模型实现不联网的屏幕操作
- 通过 MCP 让 Claude Code/Cursor 等 agent 控制屏幕执行任务
- dry-run 模式下预览 agent 将执行的步骤而不实际点击

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any 
> L124: - **Any model.** One `vendor:model` string picks the planner: OpenAI, Anthropic, Gemini, OpenRouter, Ollama, LM St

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7f50a7238fb8` · [字段定义](../../DATASET.md)*
