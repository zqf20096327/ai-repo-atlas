# blorpleapp/blorple

⭐ 61 · Dart · MIT · 推送 2026-12-23 · [GitHub](https://github.com/blorpleapp/blorple) · [官网](https://www.blorple.app) · 个人维护

**Android 离线 AI 聊天应用：手机本地运行 GGUF 模型并连接自有服务器**

面向 Android 的本地优先聊天应用与本地 LLM 运行器：用 llama.cpp 在设备上运行量化 .gguf 模型，用 LiteRT-LM 运行 .litertlm 包，也可连接 Ollama、LM Studio、vLLM 及 OpenAI 兼容端点。内置 Model Store（带 SHA-256 与 fit check 内存匹配）、PDF 问答与来源引用、离线 59 语言翻译、Stable Diffusion 文生图、语音转写、工具调用与 MCP 服务器接入，并提供本地 OpenAI 兼容服务器。通过 GitHub 发布 APK 安装，需 Android 7.0+；聊天、文档与记忆留在应用沙箱内，无账号、无订阅、无分析 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp 设备端 GGUF 推理与 LiteRT-LM 包运行
- GGUF 头读取尺寸/架构并与手机 RAM 比对的 fit check
- 关键词/语义/混合检索的本地 PDF 问答与来源引用
- Strict Offline 模式经策略网关阻断非环回流量

## 适用场景

- 在手机上离线运行本地模型聊天
- 对本地 PDF 文档提问并获得出处引用
- 连接自建 Ollama/vLLM 服务器管理多模型
- 离线翻译与设备端文生图

## 场景标签

`聊天机器人` `文档问答` `图像生成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L33: Blorple is a private, local-first offline AI chat app and local LLM runner for
> L35: `.gguf` models on-device with `llama.cpp` or `.litertlm` bundles with LiteRT-LM,
> L210: Download the APK for your phone from the

## 星数曲线

```mermaid
xychart-beta
    title "blorpleapp/blorple 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 34 --> 63
    line [36, 40, 42, 43, 44, 48, 49, 51, 52, 53, 54, 55, 57, 59, 61, 61]
```

2026-12-03 36 → 2026-12-24 61（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0d07bee30f33` · [字段定义](../../DATASET.md)*
