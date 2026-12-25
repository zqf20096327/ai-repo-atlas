# dg/ai-access

⭐ 70 · PHP · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/dg/ai-access) · [官网](https://ai-access.deegee.dev) · 个人维护

**PHP 开发者的多模型统一 AI 接入库**

面向 PHP 应用的 AI 模型接入库，为 OpenAI、Claude、Gemini、DeepSeek、Grok 提供统一接口，切换供应商只需修改客户端初始化一行。支持多轮对话、系统指令、流式输出、工具调用、推理力度设置、token 用量与缓存命中统计、批处理与嵌入。零依赖（仅 PHP 与 curl），供应商特有选项以类型化命名参数暴露；通用客户端可连接任何 OpenAI 方言端点（如 Ollama、vLLM）。要求 PHP 8.3+，通过 Composer 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五家供应商统一接口，切换仅改一行客户端代码
- 零依赖：纯 PHP 与 curl，无供应商 SDK
- 能力覆盖对话、流式、工具调用、批处理、嵌入，并按供应商以表格标注差异
- 通用客户端支持 OpenAI 方言端点（Ollama/Mistral/OpenRouter/Together/vLLM/Azure）

## 适用场景

- 在 PHP 项目中以统一代码接入多个大模型 API
- 需要在 OpenAI、Claude、Gemini 等供应商间灵活切换
- 为 PHP 应用添加聊天机器人、工具调用或流式输出功能
- 接入自建或第三方 OpenAI 兼容推理端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: AI Access for PHP
> L8: **One clean PHP interface for OpenAI, Claude, Gemini, DeepSeek and Grok.** Write your AI integration once, switch pr
> L63: composer require ai-access/ai-access

## 星数曲线

```mermaid
xychart-beta
    title "dg/ai-access 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-05", "2026-12-25"]
    y-axis "stars" 67 --> 71
    line [68, 69, 70, 70]
```

2026-11-26 68 → 2026-12-25 70（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `52916fa69f44` · [字段定义](../../DATASET.md)*
