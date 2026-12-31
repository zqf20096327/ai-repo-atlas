# RefractHub/uncensored-ai-api

⭐ 3 · 推送 2026-12-07 · [GitHub](https://github.com/RefractHub/uncensored-ai-api) · [官网](https://refracthub.com) · 组织维护

**一个 API 密钥调用 19 个未审查/消融模型的 API 网关**

独立的 LLM API 网关服务，将 GLM、DeepSeek、Kimi、Qwen、Gemma 系列的 19 个 uncensored 与 abliterated 模型聚合在一个 API 密钥之后，提供 OpenAI 与 Anthropic 两种兼容格式的 base URL，按 token 计费、无订阅。README 给出 Python/Node.js/curl 调用示例，并包含 Claude Code、Cursor、OpenCode 的接入配置与一份供编码 agent 加载的 SKILL.md。支持流式输出、工具调用与 prompt caching 透传，充值支持加密货币。 abliterated 与 uncensored 两类模型的实现方式不同（权重移除拒绝方向 vs 微调减少拒绝）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个密钥访问 19 个 uncensored/abliterated 模型，OpenAI 与 Anthropic 双格式兼容
- 支持流式输出、工具调用与 prompt caching 透传
- 附带 SKILL.md 供 Claude Code、Codex CLI 等 agent 学习调用
- 支持 USDC/USDT/BTC 等加密货币充值

## 适用场景

- 让编码 agent（Claude Code、Cursor）改两行配置即可调用这些模型
- 在现有 OpenAI SDK 代码中切换到 uncensored 模型后端
- 通过浏览器聊天界面直接试用这些模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: 19 uncensored and abliterated models (GLM, DeepSeek, Kimi, Qwen and Gemma) behind one API key. OpenAI- and Anthropic
> L8: - **Base URL (OpenAI format):** `https://refracthub.com/v1`
> L139:  Refract is an independent API gateway. Model names and trademarks belong to their owners. Fewer refusals doesn't 

## 星数曲线

```mermaid
xychart-beta
    title "RefractHub/uncensored-ai-api 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `466b121cc8df` · [字段定义](../../DATASET.md)*
