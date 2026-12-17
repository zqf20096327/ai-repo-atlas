# llamatik/Llamatik

⭐ 252 · Kotlin · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/llamatik/Llamatik) · [官网](https://www.llamatik.com) · 组织维护

**Kotlin 多平台端侧 AI SDK：LLM/语音/图像/Agent 一套 API**

面向 Kotlin Multiplatform 开发者的端侧 AI SDK，覆盖三层：core 提供对 llama.cpp、whisper.cpp、stable-diffusion.cpp 的 Kotlin 绑定，直接产出文本生成、语音转录、图像/视频生成结果；sdk 抽出聊天、模型管理、RAG 向量存储与 Agent DSL；sdk-agent 提供 AgentRuntime、权限管理、9 个平台工具与工作流引擎。默认完全离线，可选自托管服务器或远程推理，服务器连接当前为明文 HTTP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- core 层直接绑定 llama.cpp/whisper.cpp/stable-diffusion.cpp 实现端侧推理
- Agent { } DSL 与 AgentRuntime：内存、工具、工作流、权限与审计
- RAG 向量存储（持久化、余弦相似度、MMR、上下文检索）
- 支持 Android/iOS/Desktop(JVM)/WASM，含流式输出与 VLM 图像分析

## 适用场景

- 在 Android/iOS 应用中离线运行聊天与助手功能
- 构建本地 RAG 系统与混合（离线优先、在线回退）应用
- 端侧语音转文字与文生图/文生视频
- 游戏内 AI 对话与程序化剧情生成

## 场景标签

`图像生成` `视频生成` `RAG` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L87: **Llamatik** is a Kotlin Multiplatform AI SDK that covers the full stack — from low-level on-device inference to hi
> L91: - 🔬 **Inference Library** (`com.llamatik:core`) — direct Kotlin bindings to the best open-source native inference e
> L126: ### 🧠 LLM Inference (`com.llamatik:core` · llama.cpp)

## 星数曲线

```mermaid
xychart-beta
    title "llamatik/Llamatik 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17"]
    y-axis "stars" 218 --> 255
    line [221, 222, 224, 226, 227, 228, 229, 234, 237, 243, 249, 251, 252, 252]
```

2026-11-18 221 → 2026-12-17 252（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5c88d58a2f06` · [字段定义](../../DATASET.md)*
