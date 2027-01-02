# dashscope/dashscope-sdk-java

⭐ 89 · Java · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/dashscope/dashscope-sdk-java) · [官网](https://dashscope.github.io/dashscope-sdk-java/) · 组织维护 · 中文 README

**为 Java 开发者接入阿里云 Model Studio 的官方 SDK**

DashScope（阿里云 Model Studio）的 Java SDK，处于 3.0 代：单一 DashScopeClient 入口、带类型的资源树、阻塞式 SSE 流式与返回 CompletableFuture/RxJava Flowable 的异步镜像。覆盖聊天、多模态、图像/视频生成、嵌入、重排、ASR/TTS、微调、部署、文件、通义听悟、决策模型与 AgentStudio 等 API。配置经 builder/JVM 属性/环境变量/TOML 文件链解析，运行需 Java 8+，Maven Central 发布。2.x 旧 API 移至 legacy_2x 包并标记废弃，4.0 将移除。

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

- 单一 DashScopeClient 入口，同步/流式/异步三套调用形态
- 覆盖文本、多模态、音频（ASR/TTS/实时语音）、图像视频生成、微调与部署等 API
- 配置链：builder > JVM 属性 > 环境变量 > ~/.dashscope/config.toml > 默认值
- 离线本地 BPE 分词 TokenizerFactory.qwen()，无需 API key

## 适用场景

- 在 Java 服务端调用通义系模型做对话/嵌入/重排
- 接入 ASR/TTS 与实时语音会话
- 管理微调任务与模型部署
- 基于 AgentStudio 构建 agent 应用

## 场景标签

`语音 Agent` `语音识别` `语音合成` `微调` · 领域:对话与助手

## 证据(README 行号)

> L12: The Java SDK for DashScope models (Alibaba Cloud Model Studio).
> L13: This repository is on the **3.0 generation**: a single `DashScopeClient` entry point with a typed
> L130: |Resource|API path|Example|
> L151: |AgentStudio|`agentStudio()`: environments / agents / sessions / events|AgentStudioQuickStart|

## 星数曲线

```mermaid
xychart-beta
    title "dashscope/dashscope-sdk-java 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-16", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 83 --> 90
    line [84, 85, 86, 87, 88, 89, 89]
```

2026-12-04 84 → 2027-01-02 89（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f4d35b83efd2` · [字段定义](../../DATASET.md)*
