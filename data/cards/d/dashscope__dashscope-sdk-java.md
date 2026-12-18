# dashscope/dashscope-sdk-java

⭐ 86 · Java · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/dashscope/dashscope-sdk-java) · [官网](https://dashscope.github.io/dashscope-sdk-java/) · 组织维护 · 中文 README

**阿里云百炼 DashScope 的 Java SDK，接入通义等模型 API**

为阿里云 Model Studio（DashScope）模型服务提供的官方 Java SDK，3.0 版本以单一 DashScopeClient 入口封装聊天、多模态、图像/视频生成、Embedding、Rerank、语音识别合成、微调、部署、文件、AgentStudio 等资源的类型化调用，支持同步、SSE 流式与 CompletableFuture/RxJava 异步三种模式。配置经 builder、JVM 属性、环境变量、TOML 文件的链式解析，内置重试、超时、错误异常体系与本地 Mock 测试。运行需 Java 8+，2.x API 迁入 legacy_2x 包并将在 4.0 移除。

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

- 单一 DashScopeClient 入口，覆盖 chat/multimodal/audio/video/embeddings/fine-tunes 等资源
- 同步、SSE 流式与异步（CompletableFuture/RxJava Flowable）三种调用模式
- 配置链：builder > JVM 属性 > 环境变量 > ~/.dashscope/config.toml > 默认
- TokenizerFactory.qwen() 支持离线本地 BPE 分词，无需 API key

## 适用场景

- 在 Java 应用中调用通义系列模型做聊天与多模态推理
- 接入语音识别、合成与实时音频 WebSocket 通道
- 管理 Model Studio 上的微调任务与部署
- 构建工具调用与 RAG 的 agent 应用

## 场景标签

 · 领域:LLM 基础设施/模型服务接入

## 证据(README 行号)

> L12: The Java SDK for DashScope models (Alibaba Cloud Model Studio).
> L13: This repository is on the **3.0 generation**: a single `DashScopeClient` entry point with a typed
> L21: ## Installation
> L132: |Chat|`chat().completions().create / createStreaming`|ChatCompletionsCreate|

## 星数曲线

```mermaid
xychart-beta
    title "dashscope/dashscope-sdk-java 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-09", "2026-12-16", "2026-12-18"]
    y-axis "stars" 83 --> 87
    line [84, 85, 86, 86]
```

2026-11-19 84 → 2026-12-18 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5298c7ee50d8` · [字段定义](../../DATASET.md)*
