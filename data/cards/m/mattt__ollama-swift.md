# mattt/ollama-swift

⭐ 453 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mattt/ollama-swift) · [官网](https://ollama.com) · 个人维护

**给 Swift 开发者的 Ollama API 客户端库**

封装 Ollama API 的 Swift 客户端库，覆盖文本生成、流式输出、聊天、结构化输出（JSON/JSON Schema）、工具调用与多轮工具会话、图像输入、嵌入生成、thinking 模式控制、keep-alive 内存管理，以及模型列表/拉取/创建/推送/复制/删除等模型管理操作；另支持通过 ollama.com 使用云模型与网络搜索。要求 Swift 6.0+，通过 Swift Package Manager 安装，需运行 Ollama 服务端。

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

- 支持 generate/chat 及流式输出与提前取消
- 支持结构化输出（JSON 与 JSON Schema）与工具调用
- 支持 thinking 模式与多档位（如 .low/.medium/.high）控制
- 支持模型全生命周期管理：pull/push/create/copy/delete

## 适用场景

- 在 iOS/macOS 应用中接入本地或云端 Ollama 模型
- 构建带工具调用的 Swift AI 应用
- 为文本生成 JSON Schema 结构化结果
- 在 App 内管理 Ollama 模型的下载与版本

## 场景标签

 · 领域:LLM 基础设施/客户端库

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `491bea8249cf` · [字段定义](../../DATASET.md)*
