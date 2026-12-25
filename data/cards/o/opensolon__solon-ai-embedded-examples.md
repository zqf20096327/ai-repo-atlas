# opensolon/solon-ai-embedded-examples

⭐ 10 · Java · MIT · 推送 2026-12-01 · [GitHub](https://github.com/opensolon/solon-ai-embedded-examples) · [官网](https://solon.noear.org) · 组织维护 · 中文 README

**Java 多框架嵌入 Solon AI 与 MCP 的示例集**

Solon 官方示例仓库，演示 solon-ai、solon-ai-mcp、solon-ai-flow、solon-ai-agent、solon-ai-harness 在 10 余种 Java Web 框架（Solon、SpringBoot 2/3/4、SpringMVC、jFinal、Vert.X、Quarkus、WebFlux 等）中的嵌入方式。示例覆盖 LLM 调用（chatModel、tool call、skills、RAG）、MCP server/client（sse 与 streamable，支持 MCP_2025_03_26 协议）、ReActAgent 及内置知识库+harness 模式。需在 llm/_Constants 配置常量后启动；支持 java8+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一套 solon-ai 能力在 10 余种 Java 框架中的嵌入示例
- MCP server/client 示例，含 sse 与 streamable
- RAG 示例覆盖 embeddingModel、repository、splitter
- harness 模式：只读知识库挂载 + 只开放 ls/read/grep/glob 工具

## 适用场景

- 在既有 SpringBoot/Quarkus 项目里接入 Solon AI 能力
- 搭建 MCP server 或编写 MCP client 时参考示例
- 为 Java 应用配置带知识库的业务查询助手

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: solon-ai & solon-ai-mcp & solon-ai-flow & solon-ai-agent & solon-ai-harness 同时支持：java8、java11、java17、java21、java25（j
> L9: 示例内容包括：
> L16: * mcp （含 sse, streamable 示例；支持 MCP_2025_03_26 协议）

## 星数曲线

```mermaid
xychart-beta
    title "opensolon/solon-ai-embedded-examples 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `f09d0f23c54e` · [字段定义](../../DATASET.md)*
