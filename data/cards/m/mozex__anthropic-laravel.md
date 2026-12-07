# mozex/anthropic-laravel

⭐ 75 · PHP · MIT · 推送 2026-12-06 · [GitHub](https://github.com/mozex/anthropic-laravel) · [官网](https://mozex.dev/docs/anthropic-laravel) · 个人维护

**为 Laravel 开发者提供 Anthropic API 的 Facade 封装 SDK**

将 Anthropic API 以 `Anthropic::` Facade 形式接入 Laravel：覆盖 Messages、流式、工具调用、扩展思考、批处理、文件与 token 计数等 API 功能。关键机制包括 `Anthropic::fake()` 测试替身、命名连接与多租户 key、每请求事件、用量台账与按用户 token 预算、队列重试中间件、`anthropic:doctor` 诊断与 `anthropic:install` 安装命令。基于社区维护的 Anthropic PHP SDK 构建，需 PHP 8.2+。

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

- Anthropic:: Facade 覆盖全部 Anthropic API 功能
- Anthropic::fake() 测试替身与请求断言
- 用量台账、按用户 token 预算与队列重试中间件
- 命名连接、多租户 key 与批处理队列轮询

## 适用场景

- 在 Laravel 应用中接入 Claude 完成对话与流式输出
- 为多租户 SaaS 按用户配置 key 并限制 token 用量
- 用测试替身编写覆盖 AI 调用的应用测试
- 通过批处理接口以半价处理批量请求

## 场景标签

 · 领域:LLM 基础设施/客户端 SDK

## 证据(README 行号)

> L11: The Claude companion for Laravel. It puts the Anthropic API behind an `Anthropic::` facade, the Claude-specific par
> L58: **Full Anthropic API coverage.** Messages, streaming, tool use, extended thinking, web search, code execution, cita

## 星数曲线

```mermaid
xychart-beta
    title "mozex/anthropic-laravel 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-13", "2026-12-07"]
    y-axis "stars" 73 --> 76
    line [74, 75, 75]
```

2026-11-07 74 → 2026-12-07 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `857e09d11793` · [字段定义](../../DATASET.md)*
