# blorpleapp/blorple

⭐ 61 · Dart · MIT · 推送 2026-12-22 · [GitHub](https://github.com/blorpleapp/blorple) · [官网](https://www.blorple.app) · 个人维护

**Android 离线 AI 聊天应用：本地运行 GGUF 模型并可连自建服务器**

Flutter 编写的 Android（arm64-v8a/x86_64/armeabi-v7a）本地优先 AI 聊天应用与本地 LLM 运行器：设备端通过 llama.cpp 运行 .gguf 量化模型、通过 LiteRT-LM 运行 .litertlm 包，也可连接 Ollama、LM Studio、vLLM 及任意 OpenAI 兼容端点。功能覆盖本地 PDF 问答（BM25+向量混合检索与出处引用）、59 语言离线翻译、设备端 Whisper 语音听写与转录、设备端 Stable Diffusion 文生图、工具调用与 MCP 服务器接入；聊天与文档留在应用沙箱，无账号、无广告、无分析 SDK，MIT 许可。提供带 SHA256 校验的 APK 安装包，无 Play 商店上架。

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

- 设备端 llama.cpp/GGUF 与 LiteRT-LM 推理，支持 Hugging Face 搜索与哈希校验下载
- Fit check 按 GGUF 头与手机 RAM/芯片判断模型能否运行，内存压力下自动卸载
- 混合检索（BM25+向量）PDF 问答、本地记忆、AES-256-GCM 加密备份
- 工具调用与远程 MCP 服务器接入，配合单一网络策略网关与 Strict Offline Mode

## 适用场景

- 在无网络环境下用手机离线对话与翻译
- 用本地 PDF 构建带出处引用的私人知识库问答
- 通过局域网 Ollama 或 OpenAI 兼容服务器驱动手机聊天
- 依赖 Whisper 与本地模型的语音听写与音频转写

## 场景标签

`图像生成` `文档问答` `RAG` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L28: Blorple is a private, local-first offline AI chat app and local LLM runner for
> L3: **Offline AI chat app for Android. Run GGUF (llama.cpp) and LiteRT-LM models on your phone, or connect Ollama, LM St

## 星数曲线

```mermaid
xychart-beta
    title "blorpleapp/blorple 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 34 --> 63
    line [36, 40, 42, 43, 44, 48, 49, 51, 52, 53, 54, 55, 57, 59, 61, 61]
```

2026-12-03 36 → 2026-12-23 61（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `acf69e243bdb` · [字段定义](../../DATASET.md)*
