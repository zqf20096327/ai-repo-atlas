# bubbuild/republic

⭐ 84 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/bubbuild/republic) · [官网](https://getrepublic.org) · 组织维护

**统一 Python 接口调用多家 AI 提供商的 SDK**

面向开发者的 Python 库，为多家 AI 提供商提供统一接口，覆盖聊天、流式输出、工具调用与结构化输出。模型以 provider:model 命名，切换服务仅需更改名称，各服务从对应环境变量读取 API key。定位止于 provider 层，agent 循环、工具执行与网关由用户代码实现。要求 Python 3.11+，文档覆盖认证、媒体输入、embeddings、图像生成与自定义 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套接口覆盖聊天、流式、工具调用与结构化输出
- provider:model 命名切换服务，密钥经环境变量读取
- 支持媒体输入、embeddings、图像生成与自定义 provider
- 可选异步中间件可观察并改写每次调用的事件

## 适用场景

- 用统一 SDK 接入 OpenAI/Anthropic/Google/DeepSeek 等多家服务
- 在不引入 agent 框架的情况下自行编排模型调用
- 需要在提供商之间切换的应用开发

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: One Python interface for chat, streaming, tool calls, and structured output across AI providers. Republic stops at p
> L21: A model is named `provider:model`. Switch services by changing the name, such as `anthropic:MODEL_ID`, `google:MODE

## 星数曲线

```mermaid
xychart-beta
    title "bubbuild/republic 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 79 --> 85
    line [81, 82, 83, 80, 84, 84]
```

2026-10-27 81 → 2026-11-29 84（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `69aed2d04491` · [字段定义](../../DATASET.md)*
