# llamatik/Llamatik

⭐ 259 · Kotlin · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/llamatik/Llamatik) · [官网](https://www.llamatik.com) · 组织维护

**Kotlin 多平台本地 AI SDK：端上 LLM 推理/语音/生图/Agent**

面向 Kotlin Multiplatform 开发者的端上 AI SDK，覆盖 Android、iOS、Desktop（JVM）与 WASM。由三个模块组成：core 提供对 llama.cpp、whisper.cpp、stable-diffusion.cpp 的 Kotlin 绑定；sdk 提供聊天、提示模板、RAG 向量存储、模型管理与 Agent DSL；sdk-agent 提供带权限管理与审计日志的 AgentRuntime。默认完全离线运行，支持可选远程推理与自托管服务器（当前为未加密 HTTP，README 明确提示勿在不可信网络传敏感数据）。发布于 Maven Central。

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

- core 模块提供 llama.cpp/whisper.cpp/stable-diffusion.cpp 的 Kotlin 绑定
- Agent DSL 与 AgentRuntime：记忆、工具注册、工作流、权限与审计
- 端上文本生成、语音转写、文生图/文生视频，完全离线
- 共享 API 覆盖 Android、iOS、Desktop、WASM 四端

## 适用场景

- 在移动或桌面应用中集成离线 LLM 对话助手
- 构建本地 RAG 知识检索应用
- 为需要权限管控的设备端 Agent 应用复用运行时
- 端上生成图像或短视频并带进度回调

## 场景标签

`图像生成` `视频生成` `RAG` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L33: Llamatik 2.0 is a major architectural release that extracts all reusable business logic into a clean, UI-agnostic, 
> L88: **Llamatik** is a Kotlin Multiplatform AI SDK that covers the full stack — from low-level on-device inference to hi
> L92: - 🔬 **Inference Library** (`com.llamatik:core`) — direct Kotlin bindings to the best open-source native inference e

## 星数曲线

```mermaid
xychart-beta
    title "llamatik/Llamatik 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-22", "2026-12-24"]
    y-axis "stars" 224 --> 262
    line [227, 228, 229, 234, 237, 243, 249, 251, 252, 256, 259]
```

2026-11-25 227 → 2026-12-24 259（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `52761a1478de` · [字段定义](../../DATASET.md)*
