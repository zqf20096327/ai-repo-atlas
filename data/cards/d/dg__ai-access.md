# dg/ai-access

⭐ 70 · PHP · NOASSERTION · 推送 2026-11-15 · [GitHub](https://github.com/dg/ai-access) · [官网](https://ai-access.deegee.dev) · 个人维护

**PHP 库：统一接口接入 OpenAI/Claude/Gemini 等多家 AI 模型**

面向 PHP 开发者的多模型接入库：以统一接口封装 OpenAI、Claude、Gemini、DeepSeek、Grok 五家服务商，并自带一个面向 OpenAI 兼容方言的通用客户端。能力矩阵覆盖对话、推理力度、工具调用、流式、多模态输入、结构化输出、批处理与嵌入，且逐项标注各服务商差异。零依赖（纯 PHP+curl），要求 PHP 8.3+，通过 Composer 安装；切换服务商只改一行客户端初始化代码。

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

- 五家服务商加通用客户端的统一接口，切换只改一行
- 对话/流式/工具调用/批处理/嵌入等能力矩阵及逐项差异标注
- 零依赖：纯 PHP 与 curl，无第三方 SDK
- 服务商专有选项以类型化命名参数暴露，附 IDE 自动补全

## 适用场景

- 在 PHP 应用中以同一套代码接入多家 LLM 服务商并灵活切换
- 为 PHP 项目添加聊天、工具调用或流式输出能力
- 需要批处理降低成本或使用嵌入功能的 PHP 后端

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: **One clean PHP interface for OpenAI, Claude, Gemini, DeepSeek and Grok.** Write your AI integration once, switch pr
> L63: composer require ai-access/ai-access
> L66: Requires PHP 8.3 or later.

## 星数曲线

```mermaid
xychart-beta
    title "dg/ai-access 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-30", "2026-12-05", "2026-12-06"]
    y-axis "stars" 65 --> 71
    line [66, 68, 69, 70, 70]
```

2026-11-06 66 → 2026-12-06 70（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `838334b0632a` · [字段定义](../../DATASET.md)*
