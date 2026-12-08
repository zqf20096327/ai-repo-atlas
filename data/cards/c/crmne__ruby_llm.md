# crmne/ruby_llm

⭐ 4,534 · Ruby · MIT · 推送 2026-12-08 · [GitHub](https://github.com/crmne/ruby_llm) · [官网](https://rubyllm.com/) · 个人维护

**Ruby 开发者的统一 AI 框架：一套 API 接入多家模型**

面向 Ruby/Rails 开发者的 AI 框架，将模型调用、工具、Agent、评测与 Rails 约定整合在同一 API 下。提供对话与流式响应、图片/视频/语音/OCR 生成与转录、嵌入、重排序、内容审核、结构化输出等操作；通过 Active Record 持久化会话并用 Hotwire 流式输出，生成器可生成聊天界面；支持数据集驱动的 Agent 评测与成本追踪。声明接入 23 个提供商及任意 OpenAI 兼容端点，通过 bundle 安装，MIT 许可发布。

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

- chat.ask / paint / animate / transcribe / embed / rerank / moderate / ocr 等统一 API
- 23 个提供商与任意 OpenAI 兼容 API，同一套调用方式
- RubyLLM::Tool / Agent / Evaluation / Judge 支持工具调用、Agent 与评测
- Rails 集成：Active Record 持久化、Hotwire 流式、生成器与成本/OTel 观测

## 适用场景

- 在 Rails 应用中为业务加聊天、文件问答与图片生成功能
- 用 Ruby 方法定义工具让模型调用，构建可复用 Agent
- 用数据集与断言对 Agent 做回归评测并追踪成本

## 场景标签

`Agent 框架` `模型评测` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Build AI features the Ruby way: models, tools, agents, evaluations, and Rails conventions, designed together, with 
> L36: RubyLLM gives you one framework for all of them. The same `chat.ask` works with GPT, Claude, Gemini, or a model on 
> L217: More than a client for model APIs. RubyLLM gives your application the conventions, the runtime, and every piece in

## 星数曲线

```mermaid
xychart-beta
    title "crmne/ruby_llm 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4495 --> 4536
    line [4498, 4500, 4504, 4505, 4509, 4512, 4514, 4515, 4517, 4520, 4521, 4522, 4524, 4525, 4526, 4527, 4532, 4533, 4533]
```

2026-11-08 4,498 → 2026-12-08 4,533（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6aebe67845d0` · [字段定义](../../DATASET.md)*
