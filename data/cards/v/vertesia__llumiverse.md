# vertesia/llumiverse

⭐ 30 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/vertesia/llumiverse) · 组织维护

**Node.js/Bun 环境统一连接多种 LLM 提供商的驱动库**

面向 Node.js、Bun 与 TypeScript 环境的 LLM 连接层，自称类比 LLM 领域的 JDBC/ODBC。将补全、聊天、流式输出、多模态、工具调用与嵌入的调用接口规范化，使应用在不改动代码的情况下切换提供商；不提供提示词模板、链式编排等上层框架功能，只负责连接与执行协议。按模块组织，通过 pnpm 安装 core 与 drivers 两个包；要求 Node.js 24.x，Bun 支持标注为实验性。支持 AWS Bedrock、Azure OpenAI、Vertex AI、OpenAI 等 12 类提供商，README 还给出三层测试策略与 CI 配置细节。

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

- 规范化 completion、streaming、tool calling、embeddings 接口，切换提供商零代码改动
- 支持 AWS Bedrock、Azure OpenAI/Foundry、Vertex AI、OpenAI、Groq 等 12 类提供商
- 仅抽象连接与执行协议，不内置链式编排与提示词模板
- 三层测试体系：mock 功能测试、本地 live 测试与 CI 冒烟集

## 适用场景

- 后端服务需要在不改代码的前提下更换 LLM 提供商
- 构建自有框架或工具时需要底层统一调用层
- CLI 工具或后台任务中规范化调用多家模型 API

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Llumiverse** is the unified connectivity layer for the Large Language Model ecosystem. It provides a robust, modul
> L11: It solely focuses on **abstracting the connection and execution protocol**, letting you switch providers with zero 
> L22: |Provider|Completion|Chat|Streaming|Multimodal|Tool Calling|Embeddings|

## 星数曲线

```mermaid
xychart-beta
    title "vertesia/llumiverse 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-26 30 → 2026-12-25 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `95489ed38865` · [字段定义](../../DATASET.md)*
