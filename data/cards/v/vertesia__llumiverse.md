# vertesia/llumiverse

⭐ 30 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/vertesia/llumiverse) · 组织维护

**Node.js/Bun 的 LLM 统一驱动库：零改动切换多家提供商**

面向 Node.js、Bun 与 TypeScript 环境的 LLM 连接层，自称类比 LLM 生态的 JDBC/ODBC。仅抽象连接与执行协议：补全、流式、嵌入、工具调用与结构化输出均提供规范化接口，切换提供商无需改动代码。以 npm 包（@llumiverse/core 与 @llumiverse/drivers）分发，支持 12 类提供商平台；不做提示词模板、链式编排等应用框架功能，定位为 LangChain/LlamaIndex 之下的驱动层。要求 Node.js 24.x（OpenAI 驱动最低 22），Bun 为实验性支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口支持补全、聊天、流式、多模态、工具调用与嵌入
- 支持 AWS Bedrock、Azure OpenAI、Vertex AI、Groq 等 12 类平台
- 工具定义一次编写，跨提供商规范化使用
- 结构化输出自动做各提供商的 schema 转换

## 适用场景

- 后端服务中在不改代码的情况下切换 LLM 提供商
- 构建自定义编排框架时复用统一驱动层
- 为 CLI 工具或后台任务接入多家模型 API

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Llumiverse** is the unified connectivity layer for the Large Language Model ecosystem. It provides a robust, modul
> L11: It solely focuses on **abstracting the connection and execution protocol**, letting you switch providers with zero 
> L41: These are **application frameworks** that provide high-level abstractions for chains, memory, and RAG. Llumiverse i

## 星数曲线

```mermaid
xychart-beta
    title "vertesia/llumiverse 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-23 30 → 2026-12-22 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8f97b14124de` · [字段定义](../../DATASET.md)*
