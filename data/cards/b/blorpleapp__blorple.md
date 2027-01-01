# blorpleapp/blorple

⭐ 66 · Dart · MIT · 推送 2026-12-31 · [GitHub](https://github.com/blorpleapp/blorple) · [官网](https://www.blorple.app) · 个人维护

**安卓离线本地 AI 聊天应用：手机上运行 GGUF/LiteRT-LM 模型**

面向 Android 的本地优先聊天应用与本地 LLM 运行器：通过 llama.cpp 在设备上运行量化 .gguf 模型，或运行 LiteRT-LM 包，也可连接 Ollama、LM Studio、vLLM 等自控服务器。功能覆盖本地 PDF 问答（关键词/语义/混合检索与出处引用）、59 种语言离线翻译、录音转写、Stable Diffusion 文生图、MCP 工具服务器接入、OpenAI 兼容本地服务端等。数据留在应用沙箱，支持 Strict Offline Mode 与 AES-256-GCM 加密备份。安装需 Android 7.0+ 的 APK，armeabi-v7a 构建不含本地推理。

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

- llama.cpp/LiteRT-LM 设备端推理，另支持 Ollama、LM Studio、vLLM 与 OpenAI 兼容端点
- 本地文档问答与混合检索（BM25+向量），输出来源段落引用
- Strict Offline Mode 一键阻断非 loopback 流量，带网络策略审计日志
- MCP 工具服务器接入与本地 OpenAI 兼容服务端（/v1/chat/completions）

## 适用场景

- 在无网络或隐私敏感环境下使用手机本地大模型对话
- 对本地 PDF/文档做带出处的离线问答
- 把手机作为客户端连接自己局域网内的 Ollama/vLLM 服务
- 离线翻译 59 种语言或在手机上生成图像

## 场景标签

`图像生成` `文档问答` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L33: Blorple is a private, local-first offline AI chat app and local LLM runner for
> L35: `.gguf` models on-device with `llama.cpp` or `.litertlm` bundles with LiteRT-LM,
> L212: verify it against `SHA256SUMS.txt`. Requires Android 7.0 (API 24) or newer.

## 星数曲线

```mermaid
xychart-beta
    title "blorpleapp/blorple 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 33 --> 69
    line [36, 40, 42, 43, 44, 48, 49, 51, 52, 53, 54, 55, 57, 59, 61, 62, 63, 62, 64, 66]
```

2026-12-03 36 → 2027-01-01 66（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `124b90afac30` · [字段定义](../../DATASET.md)*
