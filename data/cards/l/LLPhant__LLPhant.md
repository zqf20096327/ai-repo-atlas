# LLPhant/LLPhant

⭐ 1,722 · PHP · MIT · 推送 2026-12-24 · [GitHub](https://github.com/LLPhant/LLPhant) · 组织维护

**PHP 生成式 AI 框架：为 PHP 开发者提供 LLM 应用与向量库工具**

面向 PHP 开发者的生成式 AI 框架，用于构建 LLM 应用，与 Symfony 和 Laravel 兼容。提供 LLM 接入、嵌入与向量数据库能力，当前支持 OpenAI、Anthropic、Mistral、Ollama、LM Studio 及 OpenAI API 兼容服务（如 LocalAI）。新增 JevClassifier 支持类型化分类，含 inputTokens/outputTokens 用量元数据，并可用于 QuestionAnswering 中的恶意提示注入检测。要求 PHP 8.2+，通过 Composer 安装。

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

- 支持 OpenAI、Anthropic、Mistral、Ollama、LM Studio 等多个 LLM 后端
- 与 Symfony 和 Laravel 框架兼容
- JevClassifier 类型化分类并暴露 token 用量元数据
- 支持通过 Ollama 本地运行 LLM（如 Llama 2）

## 适用场景

- 在 Symfony/Laravel 项目中接入 LLM 能力
- 用 PHP 构建 RAG 应用与向量检索
- 通过 Ollama 在本地运行 LLM 开发应用

## 场景标签

`Agent 框架` `RAG` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L1: # LLPhant - The PHP library for Gen AI and Vector Databases
> L10: We are working to expand the support of different LLMs. Right now, we are supporting OpenAI, Anthropic, Mistral, Ol
> L55: First, install LLPhant via the Composer package manager:

## 星数曲线

```mermaid
xychart-beta
    title "LLPhant/LLPhant 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1717 --> 1723
    line [1719, 1718, 1719, 1720, 1719, 1720, 1721, 1722, 1722]
```

2026-11-26 1,719 → 2026-12-25 1,722（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2dd0c2e6ebf3` · [字段定义](../../DATASET.md)*
