# dg/ai-access

⭐ 70 · PHP · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/dg/ai-access) · [官网](https://ai-access.deegee.dev) · 个人维护

**PHP 库：以统一接口接入多家 LLM 提供商**

面向 PHP 开发者的 AI 模型接入库，通过统一接口访问 OpenAI、Claude、Gemini、DeepSeek 与 Grok，切换提供商只需更改客户端初始化一行。能力覆盖多轮对话、系统指令、推理力度设置、流式输出、工具调用、token 用量与缓存命中率报告、批量处理与 embeddings，并以能力对照表标明各提供商支持差异。零依赖，仅用 PHP 与 curl；要求 PHP 8.3+，通过 Composer 安装。未覆盖的差异以类型化命名参数暴露在各提供商类上。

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

- 统一接口接入 OpenAI/Claude/Gemini/DeepSeek/Grok，切换只需改一行
- 零外部依赖，纯 PHP 加 curl
- 支持多轮对话、流式输出、工具调用与推理力度统一设置
- token 用量与缓存命中率报告，提供批量处理与 embeddings

## 适用场景

- 在 PHP 应用中接入多家 LLM 并保留切换余地
- 为聊天应用实现流式输出与多轮对话
- 用工具调用让模型执行业务代码
- 按用量与缓存命中率控制调用成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: **One clean PHP interface for OpenAI, Claude, Gemini, DeepSeek and Grok.** Write your AI integration once, switch pr
> L27: **Zero dependencies.** Pure PHP and curl. No vendor SDKs, no HTTP framework, no transitive dependency conflicts wit
> L63: composer require ai-access/ai-access

## 星数曲线

```mermaid
xychart-beta
    title "dg/ai-access 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-05", "2026-12-22"]
    y-axis "stars" 67 --> 71
    line [68, 69, 70, 70]
```

2026-11-23 68 → 2026-12-22 70（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dcc78e5d381a` · [字段定义](../../DATASET.md)*
