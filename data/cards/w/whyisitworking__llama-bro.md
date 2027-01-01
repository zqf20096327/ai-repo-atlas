# whyisitworking/llama-bro

⭐ 14 · Kotlin · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/whyisitworking/llama-bro) · [官网](https://whyisitworking.github.io/llama-bro/) · 个人维护

**给 Android 开发者的 Kotlin SDK：在手机端离线运行 GGUF 模型**

基于 llama.cpp 构建的 Kotlin SDK，让任意 GGUF 模型在 Android 手机的 NPU、GPU 或 CPU 上进程内运行，无需服务器与 API key，数据不出设备。通过 Maven Central 分发为多个模块：核心引擎、Hexagon NPU/Adreno GPU 后端、Hugging Face 下载、语法约束的 typed 输出与工具调用、嵌入与重排、本地文档检索（RAG）、语音转录与语音对话，以及暴露 llama-server HTTP API 的服务模块。要求 Android 10+ 与 arm64-v8a、Kotlin 2.2+，另提供基于公共 API 的演示聊天应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单 Kotlin API 提供 12 项进程内能力：聊天、工具、typed 输出、图像、转录、语音、嵌入、RAG、本地 server 等
- 按 Hugging Face 名称加载任意 GGUF 模型，支持断点续传与校验下载
- NPU/GPU/CPU 自动回退的后端选择与投机解码加速
- llamabro-testing 模块为 JVM 单元测试提供脚本化假引擎

## 适用场景

- 在 Android 应用中离线运行本地大模型对话
- 为模型接入可审批的工具调用与结构化输出
- 在设备端对本地文档做检索增强问答
- 把手机作为 llama-server 兼容的服务端暴露给局域网

## 场景标签

`RAG` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L5:  A Kotlin SDK built on llama.cpp. Any GGUF model, on the phone's NPU, GPU or CPU.
> L70: Maven Central. Requires Android 10+ on arm64-v8a and Kotlin 2.2+.
> L27: Twelve capabilities behind one Kotlin API, all in-process.

## 星数曲线

```mermaid
xychart-beta
    title "whyisitworking/llama-bro 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2027-01-01"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-03 10 → 2027-01-01 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f6b14779604f` · [字段定义](../../DATASET.md)*
