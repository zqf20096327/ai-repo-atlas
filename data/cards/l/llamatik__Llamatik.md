# llamatik/Llamatik

⭐ 237 · Kotlin · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/llamatik/Llamatik) · [官网](https://www.llamatik.com) · 组织维护

**Kotlin 多平台端侧 AI SDK：本地 LLM/语音转写/图像生成与 Agent 框架**

面向 Kotlin 多平台开发者的端侧 AI SDK，覆盖 Android、iOS、Desktop(JVM) 与 WASM。分三层模块：core 提供对 llama.cpp、whisper.cpp、stable-diffusion.cpp 的 Kotlin 绑定（LLM 推理、语音转写、文生图/视频）；sdk 提供聊天、模型管理、RAG 向量存储与 Agent DSL；sdk-agent 提供带权限管理、审计日志、9 个内置平台工具的 AgentRuntime。默认完全离线运行，无需 Python 与服务器；自托管服务器为可选，且当前连接为未加密 HTTP。通过 Maven Central 发布，要求 iOS 16.6+、Android API 26+、JVM 21+。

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

- core 模块提供 llama.cpp / whisper.cpp / stable-diffusion.cpp 的 Kotlin 绑定
- Agent DSL 支持 5 种记忆类型、工具注册、流式输出与工作流引擎
- sdk-agent 提供 AgentRuntime：权限→确认→动作→审计流水线与 9 个内置平台工具
- 默认完全离线、数据不出设备；可选远程推理与设备间模型共享

## 适用场景

- 在移动或桌面应用中集成本地 LLM 聊天与助手
- 构建本地 RAG 系统
- 离线优先、联网回退的混合 AI 应用
- 为 Kotlin 项目加入语音转写或文生图能力

## 场景标签

`Agent 框架` `推理引擎` `RAG` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L83: **Llamatik** is a Kotlin Multiplatform AI SDK that covers the full stack — from low-level on-device inference to hi
> L87: - 🔬 **Inference Library** (`com.llamatik:core`) — direct Kotlin bindings to the best open-source native inference e
> L94: No Python.

## 星数曲线

```mermaid
xychart-beta
    title "llamatik/Llamatik 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 204 --> 240
    line [207, 216, 218, 220, 219, 220, 221, 222, 224, 226, 227, 228, 229, 234, 237, 237]
```

2026-11-07 207 → 2026-12-07 237（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bec17b14e268` · [字段定义](../../DATASET.md)*
