# lm15-dev/lm15-python

⭐ 40 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/lm15-dev/lm15-python) · [官网](https://lm15.dev) · 组织维护

**统一请求/响应模型接入各大 LLM 提供商的 Python 库**

为所有主要 AI 模型提供商提供统一 Request/Response 抽象的 Python 参考实现：一次编写请求，可发送至 OpenAI、Anthropic、Gemini、xAI、Groq 等云端提供商或本地模型。仅依赖标准库，自带 HTTP 传输，支持同步与异步。定位为低层库：提供类型化的请求、响应、流事件、工具、媒体与错误类型及精确 JSON 序列化，不提供自动工具循环或 DSL，供其他库在其上构建自己的 AI 交互层。另有 TypeScript、Rust、Go 版本共享同一契约。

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

- 仅标准库，无必选依赖，安装体积 0.5 MiB，0 个传递依赖
- 统一 Request 模型驱动全部提供商适配器，含三个第一方适配器与 OpenAI 兼容方言适配器
- 流式事件跨提供商归一化，函数工具完整往返与提供商内置工具支持
- 错误归一化为统一错误层级，另有账号登录/OAuth 凭据路由

## 适用场景

- 以同一套代码在多个 LLM 提供商之间切换模型字符串
- 为上层 AI 库构建底层模型调用依赖
- 通过 compat 预设连接本地 Ollama/vLLM 等 OpenAI 兼容服务器
- 处理多提供商统一的流式输出、工具调用与错误分类

## 场景标签

 · 领域:LLM 基础设施/接入层

## 证据(README 行号)

> L3: One request and response model for every major AI model provider. Write a
> L12: - **Low-level on purpose.** Typed requests, responses, stream events, tools,

## 星数曲线

```mermaid
xychart-beta
    title "lm15-dev/lm15-python 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-27", "2026-12-07"]
    y-axis "stars" 29 --> 41
    line [30, 34, 37, 38, 39, 40, 40]
```

2026-11-07 30 → 2026-12-07 40（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d6bfd6c9542f` · [字段定义](../../DATASET.md)*
