# maruel/genai

⭐ 34 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/maruel/genai) · 个人维护

**Go 开发者的统一 LLM 接入库：多后端补全/工具调用/流式输出**

面向 Go 语言的 AI/LLM 接入库，为约 25 个 provider 提供统一客户端 API：同步与流式补全（含思维链）、基于 Go 反射的结构化工具调用、Go struct 直接序列化为 JSON schema 输出、嵌入、实时音视频会话、多模态输入输出（图像/PDF/音频/视频）、Web 搜索、批量处理、文件上传、token 用量与配额解析、HTTP 层录制回放的冒烟测试。无状态设计，依赖少，附各 provider 实际行为的 scoreboard 与可 go run 的示例集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 25 个 provider 的统一接入，含本地运行的 llama.cpp 与 Ollama
- 基于 Go 反射与 struct 序列化的类型安全工具调用与 JSON schema 输出
- go 1.23 迭代器流式输出，覆盖思维链与工具调用
- HTTP 层录制回放的冒烟测试与 provider 行为 scoreboard

## 适用场景

- 在 Go 服务中接入多家 LLM 后端做文本补全与流式输出
- 用 Go struct 定义工具让 LLM 调用
- 构建需要嵌入、引用、Web 搜索的 RAG 应用
- 对 API 调用做录制回放的可复现测试

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: The opinionated high performance professional-grade AI package for Go.
> L13: - **Full functionality**: Full access to each backend-specific functionality.
> L53: |Provider|🌐|Mode|➛In|Out➛|Tool|JSON|Batch|File|Cite|Text|Probs|Limits|Usage|Finish|

## 星数曲线

```mermaid
xychart-beta
    title "maruel/genai 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-23", "2026-12-08"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-08 33 → 2026-12-08 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7503a2bd9f32` · [字段定义](../../DATASET.md)*
