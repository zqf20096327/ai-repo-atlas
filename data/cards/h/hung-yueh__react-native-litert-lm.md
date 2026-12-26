# hung-yueh/react-native-litert-lm

⭐ 68 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hung-yueh/react-native-litert-lm) · [官网](https://litert.dev) · 个人维护

**React Native 端侧 LLM 推理库，基于 LiteRT-LM 运行 Gemma 等模型**

面向 React Native 开发者的端侧 LLM 推理库，接入 Google LiteRT-LM 引擎与 Nitro Modules（JSI）。加载 `.litertlm` 模型包（Gemma 4/3n/3、Qwen、Phi-4 Mini、LFM2.5）生成回复，核心机制包括加载前内存估算与 OS 压力回调、GPU/NPU 后端自动 CPU 回退、JSON Schema/regex 约束解码、类型化流式事件、工具调用与端侧 embeddings。限制：仅支持 ARM 设备/模拟器，iOS 超 ~2 GB 模型需额外 entitlement。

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

- 预检内存估算、OS 压力警告与确定性 unload() 的防崩溃层
- GPU 加速（Metal/OpenCL）与 Android NPU 路径，自动 CPU 回退
- JSON Schema/regex 约束解码与类型化流式事件（token/toolCall/thinking）
- inspectModel() 加载前读取模型包元数据，端侧 embeddings 支持

## 适用场景

- 在手机 App 内离线运行 2–4 GB 模型做对话助手
- 按自定义 Schema 做结构化抽取（票据/表单）
- App 内容的端侧语义搜索与 RAG
- 带工具调用与可见推理的 Agent 应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Gemma 4 on iPhone and Android from React Native.** On-device inference with LiteRT-LM and Nitro Modules, with firs
> L47: Both are good libraries. This one is built for a narrower job: running a multi-gigabyte model inside a phone app **
> L92: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "hung-yueh/react-native-litert-lm 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-12", "2026-12-18", "2026-12-26"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68, 68]
```

2026-11-27 65 → 2026-12-26 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `83d1eabb2ebe` · [字段定义](../../DATASET.md)*
