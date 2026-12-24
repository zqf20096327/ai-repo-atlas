# dashscope/dashscope-sdk-java

⭐ 86 · Java · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/dashscope/dashscope-sdk-java) · [官网](https://dashscope.github.io/dashscope-sdk-java/) · 组织维护 · 中文 README

**给 Java 开发者调用阿里云百炼（DashScope）模型 API 的官方 SDK**

阿里云 Model Studio（DashScope）的 Java SDK，3.0 版本以单一 DashScopeClient 入口提供类型化资源树，覆盖聊天补全、多模态、图像/视频生成、Embedding、Rerank、语音识别/合成、微调、部署、文件、通义听悟、决策模型与 AgentStudio 等接口。支持同步调用、阻塞式 SSE 流式与基于 CompletableFuture/RxJava Flowable 的异步镜像；配置经 builder/JVM 属性/环境变量/TOML 文件链解析。运行需 Java 8+；2.x 旧 API 移入 legacy_2x 包并标注废弃，将在 4.0 移除。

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

- 单一 DashScopeClient 入口 + 类型化资源树，同步/SSE 流式/异步三种调用模式
- 覆盖文本、多模态、音频、视频、Agent 等 18 类 API 入口
- 配置链解析：builder > JVM 属性 > 环境变量 > ~/.dashscope/config.toml
- TokenizerFactory.qwen() 支持离线本地 BPE 分词，无需 API key

## 适用场景

- 在 Java 服务中接入通义千问等 DashScope 模型的对话与流式输出
- 调用图像/视频生成、语音识别与合成等多模态 API
- 管理微调任务、部署与文件等 Model Studio 资源
- 将 2.x 旧代码迁移到 3.0 客户端并复用 legacy_2x 包过渡

## 场景标签

`视频生成` `语音识别` `微调` · 领域:内容生成

## 证据(README 行号)

> L12: The Java SDK for DashScope models (Alibaba Cloud Model Studio).
> L13: This repository is on the **3.0 generation**: a single `DashScopeClient` entry point with a typed
> L14: resource tree, blocking SSE streaming, and an async mirror returning `CompletableFuture` /
> L132: |Chat|`chat().completions().create / createStreaming`|ChatCompletionsCreate|
> L147: |AgentStudio|`agentStudio()`: environments / agents / sessions / events|AgentStudioQuickStart|

## 星数曲线

```mermaid
xychart-beta
    title "dashscope/dashscope-sdk-java 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-16", "2026-12-24"]
    y-axis "stars" 83 --> 87
    line [84, 85, 86, 86]
```

2026-11-25 84 → 2026-12-24 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `97d45a0fc8ec` · [字段定义](../../DATASET.md)*
