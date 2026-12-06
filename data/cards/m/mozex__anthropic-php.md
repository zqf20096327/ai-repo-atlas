# mozex/anthropic-php

⭐ 49 · PHP · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mozex/anthropic-php) · [官网](https://mozex.dev/docs/anthropic-php) · 个人维护

**面向 PHP 开发者的 Anthropic API 社区 SDK**

社区维护的 PHP SDK，接入 Anthropic API：发送消息、流式响应、工具调用、扩展思考、网页搜索、代码执行与批处理等。基于 PSR-18 HTTP 客户端构建，可与 Guzzle、Symfony HTTP Client 等配合使用；内置 ClientFake 测试客户端无需 HTTP mocking 库；参数原样透传实现向前兼容；响应为带类型的只读对象并附带速率限制元数据。需 PHP 8.2+，通过 Composer 安装，另有 Laravel 包装包。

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

- 覆盖 messages、streaming、tool use、extended thinking、web search、code execution、batches 等接口
- 内置 ClientFake 测试客户端，无需 HTTP mocking 库即可断言请求
- 参数原样透传 API，新功能无需等待 SDK 发版
- 基于 PSR-18，支持 Guzzle/Symfony HTTP Client 等多种 HTTP 客户端

## 适用场景

- 在 PHP 项目中调用 Claude 消息与流式输出
- 为 PHP 应用集成工具调用与扩展思考
- 对 API 调用编写无需 mock 服务器的单元测试
- 批量处理消息请求并读取速率限制信息

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L11: A community-maintained PHP SDK for the Anthropic API. Send messages, stream responses, call tools, use extended thi
> L51: composer require mozex/anthropic-php

## 星数曲线

```mermaid
xychart-beta
    title "mozex/anthropic-php 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-13", "2026-11-30", "2026-12-06"]
    y-axis "stars" 46 --> 50
    line [47, 48, 49, 49]
```

2026-11-06 47 → 2026-12-06 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `8c345a47cf15` · [字段定义](../../DATASET.md)*
