# RustamovAkrom/JARVIS

⭐ 161 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/RustamovAkrom/JARVIS) · 个人维护

**面向桌面用户的模块化 AI 助手：语音、记忆与电脑操作合一**

跨平台桌面 AI 助手（PyQt6），将语音对话、AI 引擎、持久记忆、桌面工具与外部集成整合到单一应用。支持 Gemini Live 实时语音，或自配 STT/LLM/TTS 的 Pipeline 引擎；提供屏幕捕获、鼠标键盘窗口操作、项目文件与终端工作区、长期记忆与后台研究任务。模型请求的工具由本地运行时验证并派发，配合权限与确认机制；通过插件与 MCP/Connected Apps 扩展。目前仅 Windows 提供打包版本，macOS/Linux 需从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini Live 实时语音或 STT/LLM/TTS 可配置 Pipeline 双路径
- 工具调用经本地运行时验证派发，含权限与审批门控
- 支持 Ollama/LM Studio/llama.cpp/vLLM 等本地模型服务接入
- MCP STDIO/HTTP/SSE 连接与 GitHub、Google Calendar、Telegram 原生适配

## 适用场景

- 通过语音与桌面助手对话并让它操作电脑
- 在选定的项目目录中用 AI 创建、解释、修改并运行代码
- 接入本地模型服务实现全本地语音工作流
- 通过 MCP 服务器为助手接入外部服务工具

## 场景标签

`AI 助手` `语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: JARVIS is a cross-platform desktop AI assistant built to connect conversational AI with the user's desktop environm
> L44: - Real-time voice conversations with Gemini Live.
> L174: Providers are selected through the Engine & Providers settings. Depending on the provider, the pipeline can use lo

## 星数曲线

```mermaid
xychart-beta
    title "RustamovAkrom/JARVIS 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 93 --> 167
    line [99, 100, 104, 106, 107, 109, 111, 116, 117, 122, 125, 128, 131, 133, 134, 139, 146, 149, 151, 155, 157, 161]
```

2026-11-18 99 → 2026-12-17 161（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `85a0ac71c02a` · [字段定义](../../DATASET.md)*
