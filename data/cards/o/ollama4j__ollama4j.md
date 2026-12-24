# ollama4j/ollama4j

⭐ 505 · Java · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ollama4j/ollama4j) · [官网](https://ollama4j.github.io/ollama4j) · 组织维护

**Java 开发者接入 Ollama 服务器的客户端库**

面向 Java 开发者的 Ollama 服务器封装库：提供文本生成（含流式）、多轮对话、函数调用与 MCP 工具调用、图像输入、向量嵌入、异步生成、模型管理（拉取/创建/删除）、认证、超时与 Prometheus 指标导出等能力。通过 Maven Central、GitHub Package Repository 或 Gradle 引入依赖，运行时需 Java 环境与一台 Ollama 服务器，也可指向兼容 Ollama API 的本地服务。开发侧提供 make 构建与基于 testcontainers/Docker 的集成测试。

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

- 文本生成、多轮对话、函数调用与 MCP 工具调用
- 多模态图像输入与文本向量嵌入
- 模型生命周期管理（列表/拉取/创建/删除）与 ping/ps 连接工具
- 内置 Prometheus 指标导出（Beta）

## 适用场景

- 在 Java 应用中调用本地 Ollama 模型做生成与对话
- 为 Java 项目添加嵌入向量能力以构建检索功能
- 集中管理 Ollama 服务器上的模型与连接状态
- 对 Java 应用的 LLM 调用做指标监控

## 场景标签

 · 领域:LLM 基础设施/客户端库

## 证据(README 行号)

> L5: A Java library (wrapper/binding) for Ollama server.
> L24: - **Text generation**: Single-turn `generate` with optional streaming and advanced options
> L56:  Java

## 星数曲线

```mermaid
xychart-beta
    title "ollama4j/ollama4j 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 504 --> 509
    line [508, 507, 506, 505, 505]
```

2026-11-25 508 → 2026-12-24 505（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `7fc453a045ca` · [字段定义](../../DATASET.md)*
