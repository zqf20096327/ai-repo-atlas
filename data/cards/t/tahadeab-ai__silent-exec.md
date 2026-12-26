# tahadeab-ai/silent-exec

⭐ 3 · Kotlin · MIT · 推送 2026-12-25 · [GitHub](https://github.com/tahadeab-ai/silent-exec) · 个人维护

**离线优先的 Android 端侧 AI 助手，支持聊天与设备任务自动化**

面向 Android 用户的阿拉伯语/英语双语 AI 助手，提供聊天、文档处理与经用户授权的设备任务执行。推理支持本地 GGUF（llama.cpp JNI）、Google LiteRT-LM 及可配置的云端/局域网 OpenAI 兼容端点。Agent 采用 Observe→Plan→Act→Verify→Recover→Continue 闭环，配合无障碍服务执行操作。发布 arm64-v8a APK；桌面客户端已冻结，开发集中于 android-agent/。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 GGUF 推理（llama.cpp JNI）与 LiteRT-LM 多运行时支持
- 闭环 Agent 执行架构（Orchestrator + AndroidActionExecutor）
- PDF/视觉附件处理与 8 个内置技能（math_evaluator、vision_ocr 等）
- 阿拉伯语/英语双语语音模式与流式输出

## 适用场景

- 在无网络的 Android 设备上运行本地模型聊天
- 通过语音与助手交互并获得阿拉伯语/英语朗读
- 让 Agent 执行用户授权的设备操作任务

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L12: SilentExec is a bilingual Android AI assistant for chat, supported documents, and user-authorized device tasks. It 
> L39:  - **Local GGUF (`llama.cpp` JNI)** with lazy on-demand loading (`"Loading model..."` pill).
> L41:  - **Cloud / LAN API** (OpenAI-compatible Gemini, Groq, OpenRouter, Ollama).

## 星数曲线

```mermaid
xychart-beta
    title "tahadeab-ai/silent-exec 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4d8caa086eab` · [字段定义](../../DATASET.md)*
