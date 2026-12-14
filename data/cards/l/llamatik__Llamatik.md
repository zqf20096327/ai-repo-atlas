# llamatik/Llamatik

⭐ 252 · Kotlin · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/llamatik/Llamatik) · [官网](https://www.llamatik.com) · 组织维护

**Kotlin 跨平台端侧 AI SDK：本地推理/语音/生图/Agent**

面向 Kotlin Multiplatform 的 AI SDK，发布为 com.llamatik:core、:sdk、:sdk-agent 三个模块：core 通过 JNI/Kotlin/Native 绑定 llama.cpp、whisper.cpp、stable-diffusion.cpp，提供文本生成、语音转写、文生图/视频的端侧推理；sdk 提供 Agent DSL、五种记忆类型、RAG 向量存储与模型下载编排；sdk-agent 提供带权限管理、审计日志与工作流引擎的 AgentRuntime。默认完全离线运行，可选远程推理；服务器连接目前为明文 HTTP。运行要求 iOS 16.6+、Android API 26+、JVM 21+。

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

- core 模块直接绑定 llama.cpp/whisper.cpp/stable-diffusion.cpp 做端侧推理
- Agent DSL 与 AgentRuntime（权限→确认→执行→审计管线，9 个内置平台工具）
- 支持 RAG 向量存储、Embedding、schema 约束 JSON 生成与 VLM 图像分析
- 跨 Android、iOS、Desktop、WASM 共享同一 Kotlin API，默认离线

## 适用场景

- 在移动或桌面应用中集成离线 LLM 对话与语音转写
- 构建带权限控制和审计的端侧 Agent 应用
- 开发离线优先、可回退在线的混合 AI 应用
- 在无 Python、无服务器环境下做本地 RAG 与文生图

## 场景标签

`推理引擎` `RAG` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L33: Llamatik 2.0 is a major architectural release that extracts all reusable business logic into a clean, UI-agnostic, 
> L87: **Llamatik** is a Kotlin Multiplatform AI SDK that covers the full stack — from low-level on-device inference to hi
> L91: - 🔬 **Inference Library** (`com.llamatik:core`) — direct Kotlin bindings to the best open-source native inference e

## 星数曲线

```mermaid
xychart-beta
    title "llamatik/Llamatik 星数(近 15 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 217 --> 255
    line [220, 221, 222, 224, 226, 227, 228, 229, 234, 237, 243, 249, 251, 252, 252]
```

2026-11-15 220 → 2026-12-14 252（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c697ab016b56` · [字段定义](../../DATASET.md)*
