# mozex/anthropic-php

⭐ 49 · PHP · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mozex/anthropic-php) · [官网](https://mozex.dev/docs/anthropic-php) · 个人维护

**PHP 开发者接入 Anthropic API 的社区维护 SDK**

社区维护的 PHP SDK，封装 Anthropic API 的消息、流式响应、工具调用、扩展思考、网页搜索、代码执行与批处理等能力。基于 PSR-18 构建，可搭配 Guzzle、Symfony HTTP Client、Buzz 等任意 HTTP 客户端；提供 ClientFake 内置测试客户端、前向兼容的参数透传、类型化只读响应对象及响应中的速率限制元信息。要求 PHP 8.2+，经 Composer 安装，另有面向 Laravel 的封装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 messages、streaming、tool use、extended thinking、web search、code execution、batches 等 API 能力
- 基于 PSR-18，支持任意 HTTP 客户端（Guzzle/Symfony/Buzz）
- 内置 ClientFake 测试客户端，无需 HTTP mock 库即可断言请求
- 参数原样透传，Anthropic 新特性无需等待 SDK 发版即可使用

## 适用场景

- 在 PHP 项目中调用 Claude 消息与流式接口
- 为 PHP 应用添加工具调用与扩展思考能力
- 在 PHPUnit 中用 ClientFake 测试 API 调用逻辑
- Laravel 项目经 Anthropic Laravel 封装包集成

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L11: A community-maintained PHP SDK for the Anthropic API. Send messages, stream responses, call tools, use extended thi
> L53: composer require mozex/anthropic-php

## 星数曲线

```mermaid
xychart-beta
    title "mozex/anthropic-php 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-25"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-11-26 48 → 2026-12-25 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5e0f26b3f04f` · [字段定义](../../DATASET.md)*
