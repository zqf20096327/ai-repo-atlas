# hung-yueh/react-native-litert-lm

⭐ 68 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hung-yueh/react-native-litert-lm) · [官网](https://litert.dev) · 个人维护

**React Native 端上 LLM 推理库，接入 LiteRT-LM**

React Native 库，通过 Nitro Modules 封装 Google LiteRT-LM，在 iOS/Android 设备上运行 .litertlm 格式模型（Gemma 4/3n/3、Qwen、Phi-4 Mini、LFM2.5）。提供内存预检与 OS 压力告警、GPU（Metal/OpenCL）与 Android NPU 后端、类型化流式事件、JSON Schema/regex 约束解码、端上 embedding 与单引擎多会话。需 RN 0.81、iOS 15.1、Android API 26；仅支持 ARM 设备，x86_64 Android 模拟器不可用。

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

- 内存安全管理：预检估计、实时跟踪、上下文预测与确定性 unload()
- GPU 加速（Metal/OpenCL）与 Android NPU 路径、推测解码
- 类型化流式事件与 JSON Schema/regex 约束解码
- 端上 embedding（EmbeddingGemma 2）支持语义搜索与 RAG

## 适用场景

- 在手机 App 内离线运行 Gemma 等模型做聊天助手
- 对收据/表单按 schema 做结构化抽取
- 应用内做不依赖服务器的语义搜索与 RAG

## 场景标签

`RAG` `语义搜索` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L3: **Gemma 4 on iPhone and Android from React Native.** On-device inference with LiteRT-LM and Nitro Modules, with firs
> L41: - 🏎️ **GPU acceleration** — Metal (iOS), OpenCL delegate (Android), with automatic CPU fallback.
> L92: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "hung-yueh/react-native-litert-lm 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-18", "2027-01-02"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68, 68]
```

2026-12-04 66 → 2027-01-02 68（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6d30cf827f64` · [字段定义](../../DATASET.md)*
