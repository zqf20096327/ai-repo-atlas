# langchain4j/langchain4j

⭐ 13,581 · Java · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/langchain4j/langchain4j) · [官网](https://docs.langchain4j.dev) · 组织维护

**Java 开发者在 JVM 上构建 LLM 应用的开源库**

LangChain4j 是一个面向 JVM 的开源 Java 库，用于构建由大语言模型驱动的应用与 Agent。核心机制：对 20+ LLM 提供商和 40+ 向量库提供统一 API，可通过依赖切换更换提供商；提供 AI Services（声明 Java 接口由库实现）、工具调用与 MCP、RAG 管线、Agent 工作流、结构化输出、聊天记忆、护栏、可观测性与测试支持。要求 Java 17 及以上，每约三周发布一个版本，beta 模块与 @Experimental API 可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.7 天,年发版 37,445 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)

## 能力要点

- 20+ LLM 提供商与 40+ 向量库的统一 API，切换不重写代码
- AI Services：声明 Java 接口，库自动实现并处理工具调用
- 支持 MCP、Agent 工作流（序列/循环/并行/监督者）、A2A 与可暂停恢复的运行
- 提供 Micrometer 指标、mock 模型测试与 model-as-a-judge 检查

## 适用场景

- 在 Spring Boot/Quarkus 等 Java 企业应用中接入 LLM 能力
- 用 Java 接口声明 AI 服务并让模型调用本地 Java 方法
- 在 Java 中搭建文档检索增强生成（RAG）管线
- 构建带工具调用与记忆的 Java Agent 应用

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L11: LangChain4j is an open-source Java library for building applications and agents powered by large language models
> L19: - **One API for many providers:** 20+ LLM providers and 40+ embedding (vector) stores. Switch between them without
> L22:  chat memory, observability and testing support.

## 星数曲线

```mermaid
xychart-beta
    title "langchain4j/langchain4j 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 13448 --> 13593
    line [13460, 13470, 13478, 13480, 13484, 13487, 13489, 13499, 13502, 13504, 13507, 13512, 13518, 13522, 13527, 13529, 13532, 13540, 13546, 13553, 13561, 13564, 13568, 13570, 13579, 13581]
```

2026-12-02 13,460 → 2026-12-31 13,581（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4792e729a68b` · [字段定义](../../DATASET.md)*
