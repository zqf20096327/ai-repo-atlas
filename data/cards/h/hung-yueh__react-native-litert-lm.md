# hung-yueh/react-native-litert-lm

⭐ 68 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/hung-yueh/react-native-litert-lm) · [官网](https://litert.dev) · 个人维护

**React Native 端侧 LLM 推理库，基于 LiteRT-LM 与 Nitro Modules**

面向 React Native 开发者的端侧大模型推理绑定库：通过 Nitro JSI 调用 Google LiteRT-LM 引擎，支持加载 .litertlm 模型包（Gemma 4/3n/3、Qwen、Phi-4 Mini、LFM2.5）在 iOS/Android 手机本地运行。核心机制包括加载前内存预估与拒绝、实时 RSS 跟踪与 OS 压力回调、typed 流式事件、JSON Schema/正则约束解码、工具调用事件、EmbeddingGemma 向量嵌入、GPU（Metal/OpenCL）与 Android NPU 后端。仅支持 ARM 设备，iOS 15.1+/Android API 26+，大于约 2GB 模型需 iOS entitlement。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载前内存预估、实时跟踪与确定性 unload()，防止 OOM 杀死应用
- JSON Schema/正则约束解码，双平台保证结构化输出
- GPU（Metal/OpenCL）与 Android NPU 后端，自动 CPU 回退，支持投机解码
- 工具调用 typed 事件与 EmbeddingGemma 端侧嵌入，支持单引擎多会话

## 适用场景

- 在中端 Android 上运行 2–4GB 模型做聊天助手而不被系统杀死
- 对接收据/表单做符合自有 schema 的结构化抽取
- 在无服务器条件下对应用内容做语义搜索和 RAG
- 构建带工具调用和可见推理过程的端侧 Agent 应用

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L1: # react-native-litert-lm
> L3: **Gemma 4 on iPhone and Android from React Native.** On-device inference with LiteRT-LM and Nitro Modules, with firs
> L41: - 🏎️ **GPU acceleration** — Metal (iOS), OpenCL delegate (Android), with automatic CPU fallback.

## 星数曲线

```mermaid
xychart-beta
    title "hung-yueh/react-native-litert-lm 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68, 68]
```

2026-11-22 65 → 2026-12-21 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `198b7295c909` · [字段定义](../../DATASET.md)*
