# dashscope/dashscope-sdk-java

⭐ 85 · Java · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/dashscope/dashscope-sdk-java) · [官网](https://dashscope.github.io/dashscope-sdk-java/) · 组织维护 · 中文 README

**接入阿里云百炼（DashScope）模型的 Java SDK**

面向 Java 开发者的 DashScope SDK，当前为 3.0 代：单一 DashScopeClient 入口配合类型化资源树，提供同步、SSE 阻塞流式与异步（CompletableFuture/RxJava Flowable）三种调用方式。覆盖对话、多模态、图像/视频生成、嵌入、重排、语音识别合成、微调、部署、文件与 AgentStudio 等能力。配置经 builder、JVM 属性、环境变量、TOML 文件链式解析；3.0 为源码与二进制不兼容破坏性更新，2.x API 迁入 legacy_2x 包并标注弃用，4.0 将移除。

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

- 单入口 DashScopeClient 的同步/流式/异步三种调用模式
- 覆盖 chat、多模态、图像视频生成、embedding、rerank、ASR/TTS、微调等 API
- 配置链：builder > JVM 属性 > 环境变量 > ~/.dashscope/config.toml > 默认值
- examples 项目含原子能力、工程实践、agent 配方四层示例，可离线 Mock 运行

## 适用场景

- 在 Java 应用中调用通义千问系列模型完成对话与多模态任务
- 管理 DashScope 上的微调任务与模型部署
- 构建基于 tool calling 与 RAG 的 Java agent 应用
- 对音频流做多路复用的实时语音识别/合成接入

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L12: The Java SDK for DashScope models (Alibaba Cloud Model Studio).
> L13: This repository is on the **3.0 generation**: a single `DashScopeClient` entry point with a typed
> L141: |Fine-tuning|`fineTunes().list / get / create`|FineTunesCreate|

## 星数曲线

```mermaid
xychart-beta
    title "dashscope/dashscope-sdk-java 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-12-09", "2026-12-12"]
    y-axis "stars" 82 --> 86
    line [83, 84, 85, 85]
```

2026-11-13 83 → 2026-12-12 85（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e2b1a10648c1` · [字段定义](../../DATASET.md)*
