# hung-yueh/react-native-litert-lm

⭐ 65 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/hung-yueh/react-native-litert-lm) · [官网](https://litert.dev) · 个人维护

**React Native 端侧 LLM 推理库，基于 LiteRT-LM 与 Nitro Modules**

为 React Native/Expo 应用提供端侧 LLM 推理的桥接库，底层使用 Google LiteRT-LM 引擎，通过 Nitro JSI 传输 token 与多媒体数据。核心机制包括：加载前的内存预估与拒绝加载、运行时 RSS 跟踪与 OS 内存压力回调、确定性 unload()；支持 Metal/OpenCL GPU 加速与 Android NPU 路径、投机解码、JSON Schema/正则约束解码、单引擎多会话、EmbeddingGemma 2 端侧向量生成与工具调用事件。仅支持 ARM 设备，运行 .litertlm 格式模型包。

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

- 加载前内存预估、OS 压力警告与确定性 unload()，防止 OOM 杀进程
- GPU 加速（iOS Metal / Android OpenCL）及 Android NPU 路径，CPU 自动回退
- JSON Schema / 正则约束解码，输出保证符合结构
- token/toolCall/thinking 类型化流式事件与 ArrayBuffer 多模态输入

## 适用场景

- 在中端 Android 手机上运行 2-4 GB 模型做聊天助手而不被系统杀掉
- 把收据、表单内容按自定义 schema 做端侧结构化抽取
- 不依赖服务器地对应用内容做语义搜索/RAG
- 在带 NPU 的设备上跑对功耗敏感的推理负载

## 场景标签

`语义搜索` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L3: **Gemma 4 on iPhone and Android from React Native.** On-device inference with LiteRT-LM and Nitro Modules, with firs
> L33: - 🔍 **Knows a model before loading it** — `inspectModel()` reads a bundle's type, modalities, context limit and pre

## 星数曲线

```mermaid
xychart-beta
    title "hung-yueh/react-native-litert-lm 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 62 --> 66
    line [63, 64, 63, 65, 65]
```

2026-10-29 63 → 2026-12-01 65（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ace4b24d1bc7` · [字段定义](../../DATASET.md)*
