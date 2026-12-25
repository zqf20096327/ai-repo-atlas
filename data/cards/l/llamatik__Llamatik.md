# llamatik/Llamatik

⭐ 259 · Kotlin · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/llamatik/Llamatik) · [官网](https://www.llamatik.com) · 组织维护

**Kotlin 跨平台本地 AI SDK：设备端 LLM、语音识别、图像生成与 Agent 框架**

面向 Kotlin Multiplatform 开发者的端侧 AI SDK，覆盖 Android、iOS、Desktop（JVM）与 WASM，分三个模块：core 提供对 llama.cpp、whisper.cpp、stable-diffusion.cpp 的 Kotlin 绑定，实现文本生成、语音转写、图像/视频生成；sdk 提供聊天、模型管理、RAG 向量存储与 Agent DSL；sdk-agent 提供带权限管理、审计日志与工作流引擎的 AgentRuntime。默认完全离线运行，可选自托管服务器做远程推理（当前为未加密 HTTP）。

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

- core 模块绑定 llama.cpp/whisper.cpp/stable-diffusion.cpp，端侧 LLM 推理、STT 与图像视频生成
- Agent { } DSL：流式输出、5 种记忆类型、内置与自定义工具、工作流审批门
- AgentRuntime 权限→确认→动作→审计流水线，9 个内置平台工具
- KV cache 复用与会话保存、LoRA 适配器热插拔、schema 约束 JSON 生成

## 适用场景

- 在 Android/iOS 应用里集成完全离线的本地大模型推理
- 构建本地 RAG 知识问答与设备端聊天助手
- 用 Kotlin DSL 搭建带工具调用与权限审计的 Agent 应用
- 端侧文生图/文生视频并保留 AI 生成元数据

## 场景标签

`Agent 框架` `推理引擎` `RAG` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Run AI locally on Android, iOS, Desktop and WASM — using a single Kotlin API.
> L88: **Llamatik** is a Kotlin Multiplatform AI SDK that covers the full stack — from low-level on-device inference to hi
> L92: - 🔬 **Inference Library** (`com.llamatik:core`) — direct Kotlin bindings to the best open-source native inference e

## 星数曲线

```mermaid
xychart-beta
    title "llamatik/Llamatik 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 224 --> 262
    line [227, 228, 229, 234, 237, 243, 249, 251, 252, 256, 259, 259]
```

2026-11-26 227 → 2026-12-25 259（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7f2ae03bd98a` · [字段定义](../../DATASET.md)*
