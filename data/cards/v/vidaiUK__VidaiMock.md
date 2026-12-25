# vidaiUK/VidaiMock

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/vidaiUK/VidaiMock) · [官网](https://vidaicontrol.com/developers/mock/) · 组织维护

**给开发者用的 LLM API 模拟服务器：零配置测试代理与 agent 工作流**

用 Rust 编写的 LLM API mock 服务器，开箱即用地模拟 OpenAI、Anthropic、Gemini、Bedrock、Azure OpenAI、Vertex AI 等端点的 HTTP 与 SSE 流式响应，并支持 Responses API 的 WebSocket 模式。内置 tool calling 与 agentic loop 终止启发式（has_tool_result），使 ADK/LangGraph/LangChain 的 agent 循环在 CI 中自然结束，无需真实 provider token 或费用。提供 Docker、独立二进制、源码构建与 Rust 库四种形态；错误注入、请求校验、请求记录等测试特性齐备。macOS/Windows 下载的二进制未做平台代码签名，首次运行可能被系统拦截。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零配置内置 20+ provider 端点，覆盖 chat/embeddings/audio/images 等接口
- Agentic loop 终止启发式：检测工具结果后切换为纯文本合成
- provider 原生格式的流式响应与错误信封（含 chaos 注入与自定义状态码）
- 四种运行形态：Docker、二进制、源码构建、进程内 Rust 库

## 适用场景

- 在 CI 中端到端测试 agent 框架工作流而不产生真实 API 费用
- 测试流式 UI/UX 与 SDK 对 provider 线格式的解析
- 模拟延迟、抖动与各类 HTTP 错误路径
- 作为 Rust 集成测试中的进程内 mock server

## 场景标签

 · 领域:LLM 基础设施/测试工具

## 证据(README 行号)

> L8: **Batteries-included mock server for LLM APIs and agents** — works instantly with OpenAI, Anthropic, Gemini, Bedrock
> L10: Run it however suits you: **Docker** for the fastest start, a **standalone binary** with no runtime to install, **f

## 星数曲线

```mermaid
xychart-beta
    title "vidaiUK/VidaiMock 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-25"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 47, 48, 48]
```

2026-11-29 46 → 2026-12-25 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b8bcb0304c51` · [字段定义](../../DATASET.md)*
