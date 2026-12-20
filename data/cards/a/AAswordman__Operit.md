# AAswordman/Operit

⭐ 10,289 · Kotlin · LGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/AAswordman/Operit) · [官网](https://operit.app) · 个人维护 · 中文 README

**面向 Android 用户的 AI Agent 平台，连接模型与设备能力执行任务**

Operit AI 是开源的 Android AI Agent 平台：将云端或本地模型接入系统功能、终端、浏览器、文件与项目工作区，通过工具调用、工作流及 ToolPkg/MCP/Skills 扩展执行信息检索、文件处理、代码开发与设备自动化。支持 OpenAI/Anthropic/Gemini 及兼容端点、MNN 与 llama.cpp GGUF 本地推理、Ollama/LM Studio 本地服务；内置 Ubuntu 24.04 用户空间终端、长期记忆、角色卡、统一扩展市场。要求 Android 8.0+ 且仅限 ARM64 设备，从 Releases 下载 APK 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入云/本地模型：MNN、llama.cpp GGUF、Ollama/LM Studio
- Android 设备自动化：无障碍、Shizuku/ADB、Root 及浏览器 Agent
- PRoot 运行 Ubuntu 24.04 终端，支持 SSH/SFTP 与多语言项目工作区
- ToolPkg/MCP/Skills 扩展市场与可视化工作流

## 适用场景

- 在手机上让 AI 执行文件处理与代码开发任务
- 通过无障碍/ADB 自动化操作 Android 应用界面
- 用浏览器 Agent 读取并交互网页内容
- 本地运行 GGUF/MNN 模型进行离线推理

## 场景标签

`AI 助手` `GUI 自动化` `浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L32: **Operit AI** is an open-source AI Agent platform for Android that supports cloud and local models, connecting them
> L74: - Run local inference with built-in MNN support or run GGUF models with llama.cpp
> L131: |**System Requirements**|Android 8.0 (API 26) or newer; ARM64 (`arm64-v8a`) devices only|

## 星数曲线

```mermaid
xychart-beta
    title "AAswordman/Operit 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 9694 --> 10343
    line [9748, 9767, 9782, 9802, 9848, 9871, 9889, 9908, 9922, 9954, 9981, 10001, 10016, 10029, 10047, 10062, 10106, 10125, 10138, 10156, 10176, 10213, 10226, 10249, 10270, 10289]
```

2026-11-21 9,748 → 2026-12-20 10,289（+541）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1a89cfb7ea37` · [字段定义](../../DATASET.md)*
