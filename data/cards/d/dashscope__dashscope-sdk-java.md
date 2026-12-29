# dashscope/dashscope-sdk-java

⭐ 87 · Java · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/dashscope/dashscope-sdk-java) · [官网](https://dashscope.github.io/dashscope-sdk-java/) · 组织维护

**阿里云 Model Studio (DashScope) 的 Java SDK，接入其模型与应用 API**

面向 Java 开发者的 DashScope（阿里云 Model Studio）官方 SDK，3.0 版本以单一 DashScopeClient 入口和类型化资源树组织，支持同步调用、阻塞 SSE 流式与返回 CompletableFuture/RxJava Flowable 的异步客户端。能力覆盖对话补全、多模态、图像/视频生成、嵌入、重排、语音识别与合成、实时语音对话、微调、部署、文件、通义听悟、决策模型、AgentStudio 及机密推理（CMaaS）。运行需 Java 8+；配置通过 builder、JVM 属性、环境变量与 TOML 文件链式解析；2.x 旧 API 迁移至 legacy_2x 包并计划在 4.0 移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 DashScopeClient 入口 + 类型化资源树，同步/SSE 流式/异步三种调用形态
- 能力覆盖 chat、多模态、图像/视频生成、embedding、rerank、ASR/TTS、实时语音、微调、AgentStudio、CMaaS
- 配置链：builder > JVM 属性 > 环境变量 > ~/.dashscope/config.toml > 默认值，支持自动重试与超时
- TokenizerFactory.qwen() 支持离线本地 BPE 分词，无需 API key

## 适用场景

- 在 Java 服务中调用 DashScope 的对话、多模态与语音 API
- 为 Qwen 系模型构建流式对话与实时语音交互应用
- 通过 SDK 管理 Model Studio 的微调、部署与文件
- 需要机密推理（TEE 证明）场景下接入 CMaaS 通道

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L12: The Java SDK for DashScope models (Alibaba Cloud Model Studio).
> L13: This repository is on the **3.0 generation**: a single `DashScopeClient` entry point with a typed
> L130: |Resource|API path|Example|

## 星数曲线

```mermaid
xychart-beta
    title "dashscope/dashscope-sdk-java 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-16", "2026-12-26", "2026-12-29"]
    y-axis "stars" 83 --> 88
    line [84, 85, 86, 87, 87]
```

2026-11-30 84 → 2026-12-29 87（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `45213118215f` · [字段定义](../../DATASET.md)*
