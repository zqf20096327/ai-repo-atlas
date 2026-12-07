# mozex/anthropic-php

⭐ 49 · PHP · MIT · 推送 2026-12-06 · [GitHub](https://github.com/mozex/anthropic-php) · [官网](https://mozex.dev/docs/anthropic-php) · 个人维护

**社区维护的 PHP SDK：接入 Anthropic API 发消息流式调用工具**

社区维护的 Anthropic API PHP SDK，通过 PSR-18 适配任意 HTTP 客户端（Guzzle/Symfony 等）。提供 messages、流式输出、工具调用、extended thinking、web search、code execution、批处理等接口的封装。内置 ClientFake 测试客户端，可在测试中排队假响应并断言请求而无需 HTTP mock；参数透传保证 API 新特性无需等待 SDK 发版；响应为带类型属性的不可变对象并提供限流元信息。要求 PHP 8.2+，经 Composer 安装。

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

- 内置 ClientFake 测试客户端，无需 HTTP mocking 库即可断言请求
- 参数透传 Anthropic API，新特性当天可用、无需等待 SDK 更新
- 基于 PSR-18，兼容 Guzzle、Symfony HTTP Client 等任意 HTTP 客户端
- 响应为 readonly 类型化对象并附带限流/令牌余量元信息

## 适用场景

- 在 PHP 项目中接入 Anthropic API 发送消息与流式响应
- 为 Claude 配置工具调用并回传执行结果
- 在测试中用假响应验证对 Anthropic API 的请求
- 以批处理方式处理大批量消息请求

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L11: A community-maintained PHP SDK for the Anthropic API. Send messages, stream responses, call tools, use extended thi
> L44: **Any HTTP client.** Built on PSR-18, so it works with Guzzle, Symfony HTTP Client, Buzz, or whatever your project 

## 星数曲线

```mermaid
xychart-beta
    title "mozex/anthropic-php 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-13", "2026-11-30", "2026-12-07"]
    y-axis "stars" 46 --> 50
    line [47, 48, 49, 49]
```

2026-11-07 47 → 2026-12-07 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1330676362c7` · [字段定义](../../DATASET.md)*
