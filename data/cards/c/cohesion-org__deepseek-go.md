# cohesion-org/deepseek-go

⭐ 363 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/cohesion-org/deepseek-go) · 组织维护

**Go 开发者接入 DeepSeek API 的类型安全 SDK**

面向 Go 开发者的 DeepSeek 平台 API 客户端库，提供类型安全接口封装 chat 补全、流式输出、思考模式、工具调用、FIM 补全、JSON 输出、文件上传、OCR、语音转文字/文字转语音、安全审查、余额与模型查询等 API 能力。除 DeepSeek 官方端点外，支持 OpenRouter、Azure、Ollama 及任意 OpenAI 兼容端点，可扩展 baseURL 接入其他 provider；通过 go get 安装，使用需自备 DeepSeek API key 与 Go 环境。MIT 许可，个人与商业使用免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式 chat 补全、思考模式与 strict 模式工具调用
- Anthropic 兼容端点客户端 NewAnthropicClient，Claude 模型名自动映射到 DeepSeek 模型
- 支持 OpenRouter、Azure、Ollama 及任意 OpenAI 兼容端点，可自定义 baseURL
- 内置 token 估算、余额查询与离线 mock 测试套件

## 适用场景

- 在 Go 项目中调用 DeepSeek 模型进行对话与流式生成
- 接入本地模型服务器（vLLM/llama.cpp/Ollama）无需 API key
- 实现代码补全（FIM）与结构化 JSON 抽取
- 统一封装 OCR、语音识别、文件与 web 搜索等 API

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L12: Deepseek-Go is a Go-based API client for the Deepseek platform. It provides a clean and type-safe interface to inte
> L31: - **External Providers**: OpenRouter, Azure, Ollama, and any OpenAI-compatible endpoint.
> L26: - **Anthropic API**: Full Anthropic-compatible endpoint support via `NewAnthropicClient` with content blocks, tool 

## 星数曲线

```mermaid
xychart-beta
    title "cohesion-org/deepseek-go 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-14", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 355 --> 364
    line [356, 357, 356, 357, 358, 359, 361, 363, 363]
```

2026-11-30 356 → 2026-12-29 363（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0e3a935be960` · [字段定义](../../DATASET.md)*
