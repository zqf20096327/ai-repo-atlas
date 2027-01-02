# llamatik/Llamatik

⭐ 263 · Kotlin · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/llamatik/Llamatik) · [官网](https://www.llamatik.com) · 组织维护

**Kotlin Multiplatform 端侧 AI SDK：本地运行 LLM、语音与图像生成**

面向 Kotlin Multiplatform 开发者的端侧 AI SDK，覆盖从底层推理到上层 Agent 编排：core 模块直接绑定 llama.cpp、whisper.cpp 与 stable-diffusion.cpp 实现文本生成、语音转写、图像与视频生成；sdk 模块提供 Agent DSL、五种记忆类型、RAG 向量存储与 Assistant 门面；sdk-agent 提供带权限、审计与工作流引擎的 AgentRuntime。发布于 Maven Central，无需手动配置原生工具链。限制：自建服务器连接当前为未加密 HTTP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- core 层 Kotlin 绑定 llama.cpp / whisper.cpp / stable-diffusion.cpp 三大本地推理引擎
- Agent Framework DSL、5 种记忆类型与带权限/审计管线的 AgentRuntime
- 完全离线的语音转写、txt2img/img2img/txt2video 与 ControlNet 生成
- 跨 Android、iOS、Desktop (JVM)、WASM 共享统一 Kotlin API

## 适用场景

- 在移动端离线运行聊天机器人与语音转写
- 构建本地 RAG 应用
- 做离线优先、在线回退的混合 AI 应用
- 为 ACP 编辑器接入本地 coding agent

## 场景标签

`Agent 框架` `推理引擎` `RAG` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L42: **Llamatik** is a Kotlin Multiplatform AI SDK that covers the full stack — from low-level on-device inference to hi
> L46: - 🔬 **Inference Library** (`com.llamatik:core`) — direct Kotlin bindings to the best open-source native inference e
> L38: Llamatik 2.x is built around a clean, UI-agnostic, publishable SDK and an Agent Framework for building agentic AI a

## 星数曲线

```mermaid
xychart-beta
    title "llamatik/Llamatik 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 226 --> 266
    line [229, 234, 237, 243, 249, 251, 252, 256, 259, 260, 262, 263, 263]
```

2026-12-04 229 → 2027-01-02 263（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a2f583f237a5` · [字段定义](../../DATASET.md)*
