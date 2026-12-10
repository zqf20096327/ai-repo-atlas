# mozex/anthropic-php

⭐ 49 · PHP · MIT · 推送 2026-12-06 · [GitHub](https://github.com/mozex/anthropic-php) · [官网](https://mozex.dev/docs/anthropic-php) · 个人维护

**给 PHP 开发者的 Anthropic API 社区 SDK**

社区维护的 PHP SDK，封装 Anthropic API：发送消息、流式响应、工具调用、扩展思考、网络搜索、代码执行、批处理等。基于 PSR-18 HTTP 客户端标准，兼容 Guzzle、Symfony HTTP Client 等任意实现；响应为只读类型化对象并提供 IDE 自动补全；内置 ClientFake 测试客户端无需 HTTP mock 库；参数直接透传 API，无需等待 SDK 发版即可使用新特性。经 Composer 安装，另有 Laravel 封装包。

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

- 支持 messages、streaming、tool use、extended thinking、web search、code execution、batches
- 基于 PSR-18，兼容 Guzzle/Symfony HTTP Client 等任意 HTTP 客户端
- 内置 ClientFake 测试客户端，可排队假响应并断言请求
- 响应为类型化只读对象，meta() 可读取速率限制信息

## 适用场景

- 在 PHP 项目中接入 Anthropic API 构建对话与 agent 功能
- 在测试中用 ClientFake 模拟 API 响应而无需 mock 库
- 在 Laravel 项目中通过配套封装包使用 Anthropic 服务

## 场景标签

 · 领域:LLM 基础设施/API SDK

## 证据(README 行号)

> L11: A community-maintained PHP SDK for the Anthropic API. Send messages, stream responses, call tools, use extended thi
> L46: **Any HTTP client.** Built on PSR-18, so it works with Guzzle, Symfony HTTP Client, Buzz, or whatever your project 

## 星数曲线

```mermaid
xychart-beta
    title "mozex/anthropic-php 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-30", "2026-12-10"]
    y-axis "stars" 46 --> 50
    line [47, 48, 49, 49]
```

2026-11-11 47 → 2026-12-10 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a7848dc947a1` · [字段定义](../../DATASET.md)*
