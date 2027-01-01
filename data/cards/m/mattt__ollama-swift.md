# mattt/ollama-swift

⭐ 453 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mattt/ollama-swift) · [官网](https://ollama.com) · 个人维护

**Swift 开发者的 Ollama API 客户端库，覆盖生成/对话/工具调用**

面向 Swift 平台（macOS/iOS/tvOS/watchOS/visionOS 等）的 Ollama API 客户端库，通过 Swift Package Manager 集成。封装文本生成与流式输出、聊天补全、结构化输出（JSON/JSON Schema）、thinking 模式、工具调用与多轮工具对话、文本与批量嵌入、System One 决策接口，以及模型列表/查询/拉取/创建/推送/复制/删除等模型管理操作；支持经代理的自定义 host 与直连 ollama.com 云端（携带 API key）。要求 Swift 6.0+ 与已运行的 Ollama 服务（测试至 v0.40.26）。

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

- 覆盖 Ollama API：生成/对话/流式、嵌入、模型管理与 blob 上传
- 支持结构化输出（JSON 与完整 JSON Schema）与 thinking 级别控制
- 工具调用定义与多轮工具对话封装
- 支持代理 base path 与 ollama.com 云端 API key 认证

## 适用场景

- 在 iOS/macOS 应用中接入本地或云端 Ollama 模型
- 在 Swift 工程中调用带 JSON Schema 的结构化输出
- 为模型封装工具并通过多轮对话完成复杂任务
- 用 Swift 代码管理模型拉取/创建/推送/删除

## 场景标签

 · 领域:LLM 基础设施/客户端 SDK

## 证据(README 行号)

> L3: A Swift client library for interacting with the
> L10: - Ollama, tested with v0.40.26

## 星数曲线

```mermaid
xychart-beta
    title "mattt/ollama-swift 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-20", "2027-01-01"]
    y-axis "stars" 451 --> 454
    line [453, 452, 453, 453]
```

2026-12-02 453 → 2027-01-01 453（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `917478da7df6` · [字段定义](../../DATASET.md)*
