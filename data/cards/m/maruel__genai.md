# maruel/genai

⭐ 36 · Go · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/maruel/genai) · 个人维护

**给 Go 开发者的多提供商统一 LLM 接入库**

Go 语言的 LLM 接入库，通过统一的 Provider 接口接入约 25 个后端，覆盖同步/流式补全、工具调用（Go struct + reflection）、结构化 JSON 输出、多模态输入输出、实时双向会话、嵌入、转录、批处理与上下文缓存等。提供基于实测的 scoreboard 记录各提供商功能支持矩阵，并内置 HTTP 层录制回放用于冒烟测试。安装方式为 go get/go run（README 示例给出 go run 命令）。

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

- 统一 Provider 接口接入约 25 个云端与本地后端（含 llamacpp/ollama）
- 工具调用与 JSON 结构化输出直接使用 Go struct，经 reflection 描述
- 支持流式输出、实时双向音视频会话、嵌入、批处理与上下文缓存
- 基于实测服务的功能 scoreboard 与 HTTP 层录制回放测试

## 适用场景

- 在 Go 项目中通过一套 API 调用多家模型服务
- 需要结构化 JSON 输出或工具调用的 LLM 应用开发
- 通过本地 llamacpp/ollama 后端运行推理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: The opinionated high performance professional-grade AI package for Go.
> L13: The scoreboard lists what each provider and model supports, measured on live services.

## 星数曲线

```mermaid
xychart-beta
    title "maruel/genai 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-27", "2026-12-31"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-12-02 34 → 2026-12-31 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ed764e54e08d` · [字段定义](../../DATASET.md)*
