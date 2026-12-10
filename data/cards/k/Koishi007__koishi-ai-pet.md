# Koishi007/koishi-ai-pet

⭐ 31 · Python · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/Koishi007/koishi-ai-pet) · 个人维护 · 中文 README

**桌面 AI 虚拟宠物：感知屏幕、与用户对话**

基于 PySide6 与 LLM 的桌面虚拟宠物，形象为东方Project的古明地恋。模型通过 API 接收消息与屏幕截图，返回对话与动作指令；支持 OpenAI 兼容接口、Google Gemini 与本机 Ollama 三种调用模式，接口报错时可自动切换备选模型。具备截图分析、窗口物理交互、SQLite 持久记忆、宠物状态参数、内置工具系统（搜索、终端、知识库、B 站等）与离线 local 模式。Windows 用 setup.bat 安装，macOS/Linux 用 setup.sh。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种调用模式：local 离线、api（OpenAI 兼容/Gemini）、ollama 本机服务，支持首选/备选模型自动切换
- 视觉感知：截图分析 + 窗口探测；物理交互：重力下落、拖拽、贴边
- SQLite 持久记忆与 RAG 知识库，语义检索可配置向量嵌入
- 内置工具系统：网页搜索、无头浏览器、终端、B 站、定时器、像素画等

## 适用场景

- 在桌面上养一个能感知屏幕、主动对话的虚拟宠物
- 通过对话让宠物执行搜索、待办、文件操作等任务
- 已有 Ollama 本地部署的用户接入本地模型驱动宠物

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: > 基于 PySide6 + LLM 的桌面 AI 虚拟宠物，形象来自东方Project的古明地恋，能感知屏幕、与窗口互动、与用户对话。
> L59: 恋恋的"智商"来自大模型（LLM）。模型通过 **API**（理解为"网络接口"）接收消息与屏幕截图，思考后返回对话和动作指令。
> L70: |`api`|调用 LLM，按「首选通道」连接（`LLM_PROVIDER`：OpenAI 兼容接口或 Google Gemini）|正常使用，选购第三方 API（Mimo、硅基流动、DeepSeek 等）或使用 Gemini|

## 星数曲线

```mermaid
xychart-beta
    title "Koishi007/koishi-ai-pet 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-18", "2026-11-23", "2026-12-10"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-11 29 → 2026-12-10 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `34ed186181fe` · [字段定义](../../DATASET.md)*
