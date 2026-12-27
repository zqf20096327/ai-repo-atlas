# ollama4j/ollama4j

⭐ 506 · Java · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ollama4j/ollama4j) · [官网](https://ollama4j.github.io/ollama4j) · 组织维护

**Java 库：让 Java 应用接入 Ollama 服务器调用本地 LLM**

面向 Ollama 服务器的 Java 封装库，提供文本生成（含流式）、多轮对话、工具/函数调用、MCP 协议调用、推理思考模式、图像多模态输入、嵌入向量生成、模型管理（拉取/创建/删除）、Basic Auth 与 Bearer 认证、超时配置及 Prometheus 指标导出（Beta）。通过 Maven Central 或 GitHub Packages 发布，另支持 Gradle 依赖；也可配合兼容 Ollama API 的本地运行时使用。运行需 Java 与 Ollama 服务器。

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

- 支持文本生成、多轮对话、工具调用与 MCP 协议调用
- 支持图像多模态输入与嵌入向量生成
- 模型管理：列出/拉取/创建/删除模型
- 内置 Prometheus 指标导出（Beta）与认证、超时配置

## 适用场景

- 在 Java 应用中调用本地 Ollama 模型做文本生成
- 为 Java 服务接入多轮对话与函数调用能力
- 管理本地 Ollama 服务器的模型生命周期

## 场景标签

 · 领域:LLM 基础设施/客户端库

## 证据(README 行号)

> L5: A Java library (wrapper/binding) for Ollama server.
> L24: - **Text generation**: Single-turn `generate` with optional streaming and advanced options

## 星数曲线

```mermaid
xychart-beta
    title "ollama4j/ollama4j 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-27"]
    y-axis "stars" 504 --> 509
    line [508, 507, 506, 505, 506, 506]
```

2026-11-28 508 → 2026-12-27 506（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `e939ab1225f0` · [字段定义](../../DATASET.md)*
