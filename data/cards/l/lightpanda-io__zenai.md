# lightpanda-io/zenai

⭐ 17 · Zig · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/lightpanda-io/zenai) · 组织维护

**Zig 开发者的 AI API 客户端库：统一接入多家 LLM 与搜索 API**

从官方 Go SDK（go-genai、openai-go、anthropic-sdk-go）移植的 Zig 客户端库，覆盖 LLM、搜索与类型化问答三类接口。LLM 部分通过 provider.Client 将 Gemini、OpenAI、Anthropic 等后端收拢到统一接口，切换后端只需改动构建 Endpoint 的一行；支持流式输出、函数调用、多轮 Chat、网关配置缓存与凭据池。安装方式为 zig fetch 拉取依赖并在 build.zig 中引入，要求 Zig >= 0.17.0。Vertex AI 提供 Express 与项目两种模式，部分功能（Embeddings、Decisions）仅在 Developer API 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- provider.Client 将多家 LLM 后端封装在统一接口之后，切换后端改动一行
- 支持流式输出、图片输入、函数调用与带历史的 Chat 会话
- gateway.Gateway 从配置构建路由端点并缓存到磁盘，断连时回退旧缓存
- 搜索模块统一封装 Tavily、Brave、Exa 等搜索 API

## 适用场景

- 在 Zig 项目中调用 Gemini/OpenAI/Anthropic 等模型 API
- 同一套代码在不同模型后端之间切换或走自建网关
- 为 agent 应用集成网络搜索能力

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Zig client for AI APIs, ported from the official Go SDKs (go-genai, openai-go, anthropic-sdk-go). It covers:
> L47: `zenai.provider.Client` wraps every LLM backend behind one interface, so switching providers means changing the lin
> L34: Requires Zig >= 0.17.0. The examples below assume `allocator`, `io`, and `environ` are in scope; with Zig's `main` 

## 星数曲线

```mermaid
xychart-beta
    title "lightpanda-io/zenai 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-31"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-12-01 14 → 2026-12-31 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9256245d8c49` · [字段定义](../../DATASET.md)*
