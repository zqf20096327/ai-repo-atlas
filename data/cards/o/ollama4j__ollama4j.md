# ollama4j/ollama4j

⭐ 507 · Java · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ollama4j/ollama4j) · [官网](https://ollama4j.github.io/ollama4j) · 组织维护

**Java 开发者对接 Ollama 服务器的客户端库**

面向 Java 开发者的 Ollama 服务器封装库：提供文本生成（含流式）、多轮对话、工具调用与 MCP 协议调用、思维输出、图像输入、向量嵌入、模型管理（拉取/创建/删除）、ping/ps 连接工具、Basic/Bearer 认证、超时与日志钩子等能力，并新增 Prometheus 指标导出（Beta）。通过 Maven Central、GitHub Packages 或 Gradle 引入依赖使用，运行需 Java 与 Ollama 服务器；集成测试使用 testcontainers 在 Docker 容器中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持生成、多轮对话、工具调用与 MCP 协议工具调用
- 支持嵌入生成、图像多模态输入与思维输出模式
- 提供模型管理、认证、超时配置与 Prometheus 指标导出
- 发布至 Maven Central 与 GitHub Maven Package 仓库

## 适用场景

- 在 Java 应用中调用本地 Ollama 模型做生成与对话
- 为 Java 服务集成 LLM 工具调用与 MCP 外部工具
- 管理 Ollama 服务器上的模型生命周期与监控请求指标

## 场景标签

 · 领域:LLM 基础设施/客户端库

## 证据(README 行号)

> L5: A Java library (wrapper/binding) for Ollama server.
> L24: - **Text generation**: Single-turn `generate` with optional streaming and advanced options
> L56:  Java

## 星数曲线

```mermaid
xychart-beta
    title "ollama4j/ollama4j 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 504 --> 509
    line [508, 507, 506, 505, 506, 507, 507]
```

2026-12-02 508 → 2026-12-31 507（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `f5015b5be227` · [字段定义](../../DATASET.md)*
