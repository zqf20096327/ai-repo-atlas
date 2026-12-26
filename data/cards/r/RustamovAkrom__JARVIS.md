# RustamovAkrom/JARVIS

⭐ 196 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/RustamovAkrom/JARVIS) · [官网](https://rustamovakrom.github.io/JARVIS/) · 个人维护

**面向桌面用户的模块化 AI 助手：语音对话+电脑操作+记忆**

基于 PyQt6 的跨平台桌面 AI 助手，把实时语音交互、可配置 AI 引擎、持久记忆、桌面工具（鼠标/键盘/窗口/应用启动）、插件系统与外部集成（GitHub、Google Calendar、Telegram、MCP 服务器）合并到一个应用中。工具调用由本地运行时校验与分发，模型无操作系统的直接无限制访问。提供 Gemini Live 与可组合的 STT/LLM/TTS 管线两条会话路径。稳定安装包目前仅面向 Windows，macOS/Linux 需从源码运行且受平台限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双引擎路径：Gemini Live 实时语音引擎 + 独立配置的 STT/LLM/TTS 管线
- 本地唤醒词检测（Hey JARVIS）与屏幕截图视觉问答
- 权限门控的桌面操作：Agent 模式需授权，高风险操作有确认门
- MCP STDIO/HTTP/SSE 连接与 OAuth 外部服务集成

## 适用场景

- 在桌面上用语音与 AI 对话并让模型代为执行电脑操作
- 给项目目录配置代码阅读、编辑与终端执行的 AI 工作区
- 通过 Ollama 等本地模型服务搭建全本地语音助手流程
- 用 MCP 服务器把外部服务工具接入助手

## 场景标签

`AI 助手` `语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: JARVIS is a cross-platform desktop AI assistant built to connect conversational AI with the user's desktop environm
> L174: Providers are selected through the Engine & Providers settings. Depending on the provider, the pipeline can use lo

## 星数曲线

```mermaid
xychart-beta
    title "RustamovAkrom/JARVIS 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 103 --> 203
    line [111, 116, 117, 122, 125, 128, 131, 133, 134, 139, 146, 149, 151, 155, 157, 161, 166, 168, 174, 176, 178, 184, 190, 194, 195]
```

2026-11-27 111 → 2026-12-26 195（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `18ef56086328` · [字段定义](../../DATASET.md)*
