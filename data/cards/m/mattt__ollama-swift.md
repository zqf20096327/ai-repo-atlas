# mattt/ollama-swift

⭐ 453 · Swift · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mattt/ollama-swift) · [官网](https://ollama.com) · 个人维护

**Swift 开发者接入 Ollama API 的客户端库**

面向 Swift 开发者的 Ollama API 客户端库，覆盖文本生成（含流式）、聊天、结构化输出（JSON/JSON Schema）、工具调用（含多轮对话）、图像输入、嵌入生成、思考模式控制、模型管理（列举/拉取/创建/推送/复制/删除）与 keep-alive 内存控制。要求 Swift 6.0+ 及多平台系统版本，通过 Swift Package Manager 安装，需配合运行中的 Ollama 服务（测试版本 v0.40.26），并支持经 API key 直连 ollama.com 云端模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持文本生成与聊天（含流式）、结构化输出与 JSON Schema
- 支持工具调用、多轮工具对话与图像消息
- 支持思考模式（think 级别）与 keep-alive 模型内存管理
- 支持模型全生命周期管理与 ollama.com 云端访问

## 适用场景

- 在 iOS/macOS 应用中调用本地 Ollama 模型生成文本或聊天
- 用 Swift 构建带工具调用的 agent 应用
- 在 Swift 项目中批量生成嵌入向量

## 场景标签

 · 领域:LLM 基础设施/客户端库

## 证据(README 行号)

> L3: A Swift client library for interacting with the
> L10: - Ollama, tested with v0.40.26
> L24: ## Usage

## 星数曲线

```mermaid
xychart-beta
    title "mattt/ollama-swift 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-20", "2027-01-02"]
    y-axis "stars" 451 --> 454
    line [452, 453, 453]
```

2026-12-03 452 → 2027-01-02 453（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `da7d79ef7be9` · [字段定义](../../DATASET.md)*
