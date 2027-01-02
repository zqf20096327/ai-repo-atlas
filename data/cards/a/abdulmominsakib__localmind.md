# abdulmominsakib/localmind

⭐ 391 · Dart · MIT · 推送 2027-01-01 · [GitHub](https://github.com/abdulmominsakib/localmind) · 个人维护

**Android/iOS 本地与自托管 LLM 聊天客户端**

基于 Flutter 的开源 LLM 聊天应用，可在手机上离线运行 GGUF 与 LiteRT 模型（经 llamadart 与 flutter_edge_ai），或连接 Ollama、LM Studio、OpenRouter、Requesty 及任意 OpenAI 兼容服务器。支持 MCP 工具调用、流式响应、STT/TTS、多模态附件、模型管理、对话本地存储与端到端加密的 S3 同步。提供 App Store、Google Play 与 GitHub Releases 安装包，也可用 FVM 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线运行 GGUF 与 LiteRT 模型（llamadart + flutter_edge_ai）
- 内置 MCP 工具集成，支持全局与聊天级开关
- Android 本地 OpenAI 兼容 API 端点，供其他应用调用已加载模型
- 对话仅本地存储，可选端到端加密 S3 云同步

## 适用场景

- 在手机上完全离线运行本地模型进行对话
- 连接自有 Ollama/LM Studio 服务器管理多个模型
- 为模型接入 MCP 工具实现文件、Web API 等操作

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: LocalMind is an open-source Android and iOS chat app for LLMs. Run GGUF and LiteRT models fully offline on your phon
> L43: - **On-Device AI Support (iOS & Android)**: Private, fast, and offline. Run powerful GGUF and LiteRT models (Gemma,

## 星数曲线

```mermaid
xychart-beta
    title "abdulmominsakib/localmind 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 354 --> 394
    line [357, 361, 363, 364, 365, 367, 368, 369, 373, 374, 376, 377, 379, 380, 384, 387, 389, 390, 391, 391]
```

2026-12-04 357 → 2027-01-02 391（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8e97df4ad4b4` · [字段定义](../../DATASET.md)*
