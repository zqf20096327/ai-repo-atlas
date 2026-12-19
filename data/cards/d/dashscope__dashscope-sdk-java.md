# dashscope/dashscope-sdk-java

⭐ 86 · Java · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/dashscope/dashscope-sdk-java) · [官网](https://dashscope.github.io/dashscope-sdk-java/) · 组织维护 · 中文 README

**接入阿里云百炼（DashScope）模型 API 的 Java SDK**

面向 Java 开发者封装 DashScope（Alibaba Cloud Model Studio）服务的客户端库，3.0 版提供单一 DashScopeClient 入口、类型化资源树、同步 SSE 流式与基于 CompletableFuture/RxJava Flowable 的异步调用。能力覆盖对话、多模态、图像/视频生成、嵌入、重排、语音识别/合成、微调、文件管理及 AgentStudio 等。运行需 Java 8+，经 Maven Central 分发；2.x API 已迁移至 legacy_2x 包并将在 4.0 移除。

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

- 单一 DashScopeClient 入口，同步/异步/流式三种调用形态
- 覆盖 chat、多模态、图像/视频生成、嵌入、重排、ASR/TTS、微调、文件等接口
- 配置链支持环境变量、JVM 属性与 ~/.dashscope/config.toml，含自动重试与超时
- TokenizerFactory.qwen() 支持离线本地 BPE 分词，无需 API key

## 适用场景

- 在 Java 应用中调用通义千问等百炼模型的对话与多模态接口
- 为业务系统集成图像/视频生成与语音识别合成能力
- 对服务端模型做微调、部署与文件管理

## 场景标签

 · 领域:AI 服务 SDK/LLM 接入

## 证据(README 行号)

> L12: The Java SDK for DashScope models (Alibaba Cloud Model Studio).
> L13: This repository is on the **3.0 generation**: a single `DashScopeClient` entry point with a typed
> L132: |Chat|`chat().completions().create / createStreaming`|ChatCompletionsCreate|
> L140: |Speech recognition / synthesis|`audio().asr() / tts() / voices() / realtime()`|audio examples|

## 星数曲线

```mermaid
xychart-beta
    title "dashscope/dashscope-sdk-java 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-09", "2026-12-16", "2026-12-19"]
    y-axis "stars" 83 --> 87
    line [84, 85, 86, 86]
```

2026-11-20 84 → 2026-12-19 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `527263bb1a10` · [字段定义](../../DATASET.md)*
