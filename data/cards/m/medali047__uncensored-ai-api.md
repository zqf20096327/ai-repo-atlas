# medali047/uncensored-ai-api

⭐ 51 · Shell · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/medali047/uncensored-ai-api) · [官网](https://apixoai.online/?src=gh-one) · 组织维护

**无审查/ abliterated 模型的统一 API 网关：一个 key 接入 67+ 模型**

Apixo 是一个模型聚合 API 服务，通过单一 OpenAI 与 Anthropic 兼容端点提供 67+ 模型，其中 24 个为 uncensored / abliterated 版本（GLM、DeepSeek、Kimi、Qwen3、Gemma 等）。仓库本身仅含文档与示例：模型 ID、价格表、配置文件、各工具接入指南（Claude Code、Cline、Cursor、OpenCode 等）、SDK 示例，以及对每个 uncensored 模型跑 37 个任务的自建 refusal 基准测试结果。计费为按 token 预付，支持加密货币充值，提供免费试用额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 API key 提供 OpenAI 与 Anthropic 双格式端点（/v1/chat/completions、/v1/responses、/v1/messages）
- 24 个 uncensored / abliterated 模型，声明不存储请求的 prompts 与 responses
- 37 任务自建基准（编码/推理/指令/拒绝测试），附各模型原始回答
- 支持加密货币充值与按 token 计费

## 适用场景

- 给编码 Agent（Claude Code/Cline/Cursor）换接无拒绝行为的模型
- 一个 key 在多个模型间切换而不改客户端
- 查阅各 uncensored 模型的价格、上下文与基准分数

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Uncensored & abliterated AI models + every top model. One API key.**
> L106: - 🧾 **Both API formats** — `/v1/chat/completions`, `/v1/responses` and `/v1/messages`. Streaming, tool calling, im

## 星数曲线

```mermaid
xychart-beta
    title "medali047/uncensored-ai-api 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 54
    line [18, 19, 20, 23, 25, 30, 32, 34, 37, 38, 39, 42, 45, 46, 49, 51, 51]
```

2026-12-04 18 → 2027-01-02 51（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `dfac8fc53305` · [字段定义](../../DATASET.md)*
