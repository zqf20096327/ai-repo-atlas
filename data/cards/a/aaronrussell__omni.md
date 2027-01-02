# aaronrussell/omni

⭐ 17 · Elixir · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/aaronrussell/omni) · [官网](https://omni.hexdocs.pm) · 个人维护

**面向 Elixir 开发者的多 LLM API 统一客户端库**

以 Hex 包形式发布的 Elixir LLM 客户端，统一接口覆盖文本生成、流式响应、工具调用、结构化输出、thinking 选项与决策模型查询。内置 Anthropic、OpenAI、Google 等 17 个 provider，可按 models.dev 目录中的 id 加载其他 provider，自建推理服务器仅需配置即可接入；内置数千个模型的限额、价格与能力目录，支持实时更新。通过 mix 依赖引入，API key 从各 provider 的标准环境变量读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个接口接入多个 provider，内置 17 个并支持 models.dev 目录中的任意 provider
- 所有文本请求默认流式，支持事件级处理或等待完整响应
- 工具调用：传入 schema 与 handler，库自动运行工具并将结果回传
- 决策模型接口：类型化问题返回概率，支持 TypeSafe System One 与 OpenAI Decisions API

## 适用场景

- 在 Elixir 应用中统一调用多家 LLM API
- 为 agent 开发实现带 schema 的工具调用循环
- 对工单/文本做分类打分的决策类任务
- 需要结构化 JSON 输出并自动校验重试的场景

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Universal Elixir client for LLM APIs.**
> L14: - **One API, many providers.** Anthropic, OpenAI, Google and 14 more are built in. Any provider in the models.dev c

## 星数曲线

```mermaid
xychart-beta
    title "aaronrussell/omni 星数(近 2 点)"
    x-axis ["2026-11-13", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-13 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `23a2da8447df` · [字段定义](../../DATASET.md)*
