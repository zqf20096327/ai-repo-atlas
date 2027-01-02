# smartworldarafath/Local-AI

⭐ 24 · Kotlin · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/smartworldarafath/Local-AI) · [官网](https://github.com/smartworldarafath/Local-AI/releases) · 个人维护

**Android 本地优先 AI 助手：多模型对话、RAG 记忆与工具执行**

面向 Android 14+ 设备的开源 AI 助手应用，全部数据（对话、API key、向量嵌入、工具执行）保存在本机沙箱内，无遥测与中间服务器。核心机制包括：多提供商 LLM 路由（62 个预置，支持 OpenAI 兼容端点）、本地向量嵌入 + SQLite 的 RAG 长期记忆、内置工具调用循环（最多 256 步）、MCP 客户端（SSE/Streamable-HTTP）、PRoot 无 root Linux 沙箱运行 Python 与 shell，以及 Ktor 内嵌 Web 服务器供局域网浏览器控制。提供通用 APK 安装包（180.8 MB）或 Gradle 源码构建（需 JDK 17、Android SDK、Node.js、NDK/CMake）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商路由：62 个预置 + 自定义 OpenAI 兼容端点
- 本地 RAG 记忆：向量嵌入存于设备，余弦相似度召回
- 内置工具调用与 MCP 客户端（SSE / Streamable-HTTP）
- PRoot Linux 沙箱无需 root 运行 Python 与 shell 脚本

## 适用场景

- 在手机上私密使用 GPT/Claude/Gemini 或本地模型对话
- 让模型执行手机端任务：生成图像、语音、通知、定时消息
- 阅读 PDF/Word/图片并向模型提问（多模态）
- 在电脑浏览器上通过局域网 Web UI 控制手机端助手

## 场景标签

`AI 助手` `聊天机器人` `Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source, on-device AI assistant for Android
> L56:  AI Architecture Multi-Provider Engine (OpenAI, Gemini, Claude, ComfyUI, Ollama, SiliconFlow)
> L67: |**Keep long-term context without cloud memory**|Local RAG memory: episodic chunks embedded by an embedding model y

## 星数曲线

```mermaid
xychart-beta
    title "smartworldarafath/Local-AI 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 25
    line [13, 14, 13, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 24]
```

2026-12-04 13 → 2027-01-02 24（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `46b67529fceb` · [字段定义](../../DATASET.md)*
