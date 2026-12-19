# maruel/genai

⭐ 35 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/maruel/genai) · 个人维护

**面向 Go 开发者的多后端 LLM 统一接入库**

Go 语言 AI 包，通过统一的 Provider 接口接入 20 余个模型后端。提供基于反射的工具调用、Go 结构体原生 JSON 序列化、流式输出、多模态输入（音频/图像/PDF/视频）、Realtime 双向会话、嵌入、批处理、转录、上下文缓存与模型发现等能力。附带基于线上服务实测的 scoreboard 功能矩阵，示例通过 go run 直接运行，需配置各家 API key。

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

- 基于反射的工具调用与 Go 结构体 JSON 序列化，无需手写 JSON
- 统一 Provider 接口覆盖 20+ 后端，含本地运行时 llamacpp 与 ollama
- 支持流式输出、Realtime 双向会话、嵌入、批处理与上下文缓存
- 基于线上实测生成各后端功能支持 scoreboard

## 适用场景

- 在 Go 项目中统一接入多家 LLM 后端
- 实现带工具调用的 Agent 或结构化输出流程
- 通过 llamacpp/ollama 后端在本地运行推理
- 用批处理接口做离峰时段的大规模生成任务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: The opinionated high performance professional-grade AI package for Go.
> L13: The scoreboard lists what each provider and model supports, measured on live services.

## 星数曲线

```mermaid
xychart-beta
    title "maruel/genai 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-09", "2026-12-19"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-20 33 → 2026-12-19 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d037ec118394` · [字段定义](../../DATASET.md)*
