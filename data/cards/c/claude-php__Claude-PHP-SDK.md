# claude-php/Claude-PHP-SDK

⭐ 148 · PHP · MIT · 推送 2026-12-08 · [GitHub](https://github.com/claude-php/Claude-PHP-SDK) · [官网](https://dalehurley.com) · 个人维护

**PHP 开发者接入 Anthropic Claude API 的非官方客户端**

由个人开发者独立构建的 PHP 8.1+ 客户端库，宣称与官方 Python SDK 功能一一对应。覆盖消息收发、流式响应、多轮对话、工具调用（含自动工具循环）、扩展思考、图像/PDF/Files API、批处理、结构化输出、服务端工具（代码执行、网页抓取）。另提供 Laravel 一方包与 Symfony 配置示例，支持 Azure AI Foundry/AWS Bedrock/Vertex AI 三类云平台接入，附带 85+ 示例与 17 个教程。要求 PHP 8.1+、Composer 与 Anthropic API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持流式、工具调用、批处理、结构化输出与扩展思考等 API 能力
- 提供 Laravel 一方包（服务提供者/facade）与 Symfony 配置示例
- 内置 Azure AI Foundry、AWS Bedrock、Google Vertex AI 三类云平台客户端类
- 附带 85+ 可运行示例与 17 个渐进式教程

## 适用场景

- 在 PHP 项目中调用 Claude API 实现对话与内容生成
- 为 Laravel/Symfony 应用集成 Claude 能力
- 构建带工具调用的 agentic 系统（教程系列覆盖）

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L7: The unofficial PHP client for the Anthropic Claude API. Requires PHP 8.1+, Composer, and an Anthropic API key.
> L61: Define tools with a name, description, and JSON Schema input definition. Claude calls them; your code runs them.

## 星数曲线

```mermaid
xychart-beta
    title "claude-php/Claude-PHP-SDK 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 147 --> 149
    line [148, 148]
```

2026-11-27 148 → 2026-12-26 148（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `da4f4c66337d` · [字段定义](../../DATASET.md)*
