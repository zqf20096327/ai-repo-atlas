# crmne/ruby_llm

⭐ 4,552 · Ruby · MIT · 推送 2026-12-28 · [GitHub](https://github.com/crmne/ruby_llm) · [官网](https://rubyllm.com/) · 个人维护

**Ruby 开发者的统一 AI 框架：一套 API 接入多家模型**

面向 Ruby/Rails 开发者的 AI 框架，将聊天、图像/视频/音频生成、转录、OCR、嵌入、重排、审核等操作收拢到同一套 API（chat.ask/paint/embed 等），统一各家模型服务商的差异。支持工具调用、Agent 定义、结构化输出、评估（Evaluation/Judge）、MCP 连接；Rails 侧提供 Active Record 持久化、Hotwire 流式输出与生成器。通过 bundle 安装 gem 使用，模型接入需自行配置各家 API key。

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

- 28 家服务商共用一套 API，含 OpenAI 兼容端点与本地 Ollama
- 覆盖聊天、图像/视频/音乐生成、转录、OCR、嵌入、重排、审核等操作
- 工具调用、Agent、评估与 MCP 的内置约定
- Rails 集成：Active Record 持久化、Hotwire 流式、成本追踪与 OpenTelemetry

## 适用场景

- 在 Rails 应用中添加聊天与文件问答功能
- 为应用接入多家模型并按模型注册表比较能力与价格
- 用 Ruby 定义带工具的 Agent 并跑数据集评估
- 对接本地模型端点而无需重写应用代码

## 场景标签

`Agent 框架` `模型评测` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The Ruby AI framework
> L5:  Build AI features the Ruby way: models, tools, agents, evaluations, and Rails conventions, designed together, with 
> L217: More than a client for model APIs. RubyLLM gives your application the conventions, the runtime, and every piece in

## 星数曲线

```mermaid
xychart-beta
    title "crmne/ruby_llm 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4524 --> 4557
    line [4526, 4527, 4532, 4533, 4534, 4538, 4539, 4540, 4542, 4545, 4546, 4547, 4549, 4550, 4549, 4551, 4552, 4553, 4555, 4552, 4552]
```

2026-12-03 4,526 → 2027-01-01 4,552（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ac4ac62f2364` · [字段定义](../../DATASET.md)*
