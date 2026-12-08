# blorpleapp/blorple

⭐ 44 · Dart · MIT · 推送 2026-12-07 · [GitHub](https://github.com/blorpleapp/blorple) · [官网](https://www.blorple.app) · 组织维护 · 中文 README

**Android 本地离线 AI 聊天应用：设备端运行 GGUF 模型并连接自有服务器**

基于 Flutter 的 Android 本地优先 AI 聊天应用，在手机上运行开源语言模型（llama.cpp/GGUF、LiteRT-LM），也可连接用户自控的 Ollama、LM Studio、vLLM 或任意 OpenAI 兼容端点。功能覆盖流式回复、会话分支、人格与技能管理、文档导入与 RAG 检索（BM25+向量）、Whisper 语音转录、ML Kit 翻译、Stable Diffusion 文生图及工具调用。无账号、无广告，通过单一策略网关管理网络连接并提供严格离线模式。提供 APK 安装包及源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 设备端 llama.cpp(GGUF) 推理，支持 Hugging Face 搜索与哈希校验下载
- 文档导入与关键词/语义/混合检索（BM25+向量）及来源引用
- 设备端 Whisper 语音转录、ML Kit 59 语言翻译、Stable Diffusion 文生图
- 本地 OpenAI 兼容服务器、网络策略网关与严格离线模式

## 适用场景

- 在手机上无账号地离线运行本地语言模型聊天
- 导入 PDF/文档做本地检索问答并附带出处引用
- 连接家里或局域网的 Ollama/OpenAI 兼容服务器
- 手机端翻译、语音转录与文生图

## 场景标签

`聊天机器人` `RAG` `图像生成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: **Private AI that lives on your phone. A local-first AI chat app for Android.**
> L24: Blorple runs open language models on your Android phone and can also talk to
> L31: - **llama.cpp (GGUF):** on-device inference through

## 星数曲线

```mermaid
xychart-beta
    title "blorpleapp/blorple 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 35 --> 45
    line [36, 40, 42, 43, 44, 44]
```

2026-12-03 36 → 2026-12-08 44（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2e1d6bb8fb7a` · [字段定义](../../DATASET.md)*
