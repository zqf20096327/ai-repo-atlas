# medali047/uncensored-ai-api

⭐ 49 · Shell · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/medali047/uncensored-ai-api) · [官网](https://apixoai.online/?src=gh-one) · 组织维护

**一个 key 调用无审查/去除审查模型与主流模型的付费 API 服务**

Apixo 是一个 LLM API 聚合服务：通过单一 key 提供兼容 OpenAI（/v1/chat/completions、/v1/responses）与 Anthropic（/v1/messages）两种格式的接口，模型覆盖无审查/去除审查版本（GLM-5.3、DeepSeek V4、Kimi K3、Qwen3、Gemma）及 Claude、GPT、Gemini 等官方模型，按 token 计费，支持加密货币充值与免费试用。仓库本身只含文档：模型清单与价格、配置示例、接入指南（Claude Code/Cline/Cursor 等）以及 37 项任务的自测基准结果，不含服务源码。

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

- 一个 key 同时兼容 OpenAI 与 Anthropic 两种 API 格式，支持流式、工具调用、图像与推理
- 提供 16 个无审查/去除审查模型及官方模型，模型 ID 即可切换
- 发布 37 任务自测基准（编码/推理/指令/自由度）与 20 条拒答对比原始回答
- 支持加密货币充值、预付余额计费与免费试用额度

## 适用场景

- 在 Claude Code、Cline、Cursor 等编码工具中接入无审查模型
- 用一份密钥调用多家厂商模型并按量付费
- 查看各无审查模型在拒答测试与编码任务上的原始表现

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 54 models OpenAI + Anthropic compatible Uncensored Benchmark Pay with crypto Free trial
> L87: - 🧾 **Both API formats** — `/v1/chat/completions`, `/v1/responses` and `/v1/messages`. Streaming, tool calling, ima
> L136:  This repository contains documentation and examples only. It is not the source code of the service. ⭐ Star it to 

## 星数曲线

```mermaid
xychart-beta
    title "medali047/uncensored-ai-api 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 7 --> 52
    line [10, 13, 18, 19, 20, 23, 25, 30, 32, 34, 37, 38, 39, 42, 45, 46, 49, 49]
```

2026-12-02 10 → 2026-12-31 49（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ffdd4c205e99` · [字段定义](../../DATASET.md)*
