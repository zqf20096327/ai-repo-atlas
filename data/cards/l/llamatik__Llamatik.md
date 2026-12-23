# llamatik/Llamatik

⭐ 256 · Kotlin · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/llamatik/Llamatik) · [官网](https://www.llamatik.com) · 组织维护

**Kotlin 多平台端侧 AI SDK：本地 LLM、语音转写与图像生成**

面向 Kotlin Multiplatform 的端侧 AI SDK，覆盖 Android、iOS、Desktop（JVM）与 WASM，分三个模块：core 提供 llama.cpp/whisper.cpp/stable-diffusion.cpp 的 Kotlin 绑定，支持文本生成、语音转写、文生图/文生视频；sdk 提供聊天、模型管理、RAG 向量存储与 Agent Framework DSL；sdk-agent 提供带权限管理与审计日志的 AgentRuntime。默认完全离线运行，无需 Python 与服务器，可选自托管服务器做远程推理（当前为未加密 HTTP）。2026 年获 Kotlin Foundation Grant。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Kotlin API 封装 llama.cpp / whisper.cpp / stable-diffusion.cpp 三个推理引擎
- Agent Framework DSL：记忆（5 种）、工具、流式输出、工作流与事件钩子
- RAG 向量存储（余弦相似度、MMR、retrieveContext）与 embeddings 支持
- 默认全离线运行，模型与数据不出设备，支持设备间模型共享

## 适用场景

- 在 Android/iOS 应用中集成离线端侧聊天与助手
- 构建本地 RAG 系统
- 离线语音转写与设备端图像/视频生成
- 开发带工具调用与权限管理的 agent 应用

## 场景标签

`Agent 框架` `图像生成` `RAG` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Run AI locally on Android, iOS, Desktop and WASM — using a single Kotlin API.
> L88: **Llamatik** is a Kotlin Multiplatform AI SDK that covers the full stack — from low-level on-device inference to hi
> L92: - 🔬 **Inference Library** (`com.llamatik:core`) — direct Kotlin bindings to the best open-source native inference e

## 星数曲线

```mermaid
xychart-beta
    title "llamatik/Llamatik 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-22", "2026-12-23"]
    y-axis "stars" 225 --> 258
    line [227, 228, 229, 234, 237, 243, 249, 251, 252, 256, 256]
```

2026-11-24 227 → 2026-12-23 256（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `69c34ead8a83` · [字段定义](../../DATASET.md)*
