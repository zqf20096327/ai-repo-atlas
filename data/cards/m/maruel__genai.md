# maruel/genai

⭐ 35 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/maruel/genai) · 个人维护

**Go 语言的统一 LLM 接入库：多后端客户端与类型化工具调用**

面向 Go 开发者的 LLM 客户端库，统一封装 25+ 后端的同步/流式/实时/嵌入调用。关键机制：基于反射的工具调用（Go struct 直接声明）、原生 JSON struct 序列化解码回复、`Provider.SystemOne()` 类型化决策推断、HTTP 层录制回放的冒烟测试、基于各 provider 实际行为生成的 scoreboard 能力矩阵。设计为无状态、少依赖；限制为后端能力覆盖依赖各 provider 自身支持程度（见 scoreboard 中 ❌/💨 标记）。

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

- 25+ 后端统一客户端（Anthropic/Gemini/OpenAI/DeepSeek/Ollama/llama.cpp 等），含 sync/stream/realtime/embedding 模式
- 基于反射的工具调用：以 Go struct 描述工具，无需手写 JSON
- HTTP 层录制回放冒烟测试，testdata 保存真实调用轨迹
- 按 provider 实际行为生成 scoreboard 能力矩阵（工具调用/JSON/Batch/引用等）

## 适用场景

- 在 Go 服务中接入多家 LLM 后端并保持类型安全
- 为 LLM 应用注册 Go 结构体形式的工具调用
- 用录制回放做离线冒烟测试以控制 API 成本
- 比较各 provider 对工具调用、JSON schema、引用等特性的实际支持情况

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: The opinionated high performance professional-grade AI package for Go.
> L13: - **Full functionality**: Full access to each backend-specific functionality.
> L53: |Provider|🌐|Mode|➛In|Out➛|Tool|JSON|Batch|File|Cite|Text|Probs|Limits|Usage|Finish|

## 星数曲线

```mermaid
xychart-beta
    title "maruel/genai 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-23", "2026-12-09", "2026-12-12"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-13 33 → 2026-12-12 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `85e54daa693b` · [字段定义](../../DATASET.md)*
