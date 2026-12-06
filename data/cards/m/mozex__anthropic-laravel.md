# mozex/anthropic-laravel

⭐ 75 · PHP · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mozex/anthropic-laravel) · [官网](https://mozex.dev/docs/anthropic-laravel) · 个人维护

**为 Laravel 开发者接入 Anthropic API 的 Claude 集成包**

Laravel 框架的 Claude 集成包，将 Anthropic API 封装在 `Anthropic::` facade 之后，覆盖 Messages、流式输出、tool use、extended thinking、token 计数与 Message Batches 等全部 API 能力。提供命名连接与按租户密钥、每次请求的事件分发、`Anthropic::fake()` 测试替身、用量台账与每日 token 预算、队列重试中间件、`anthropic:doctor` 诊断命令。基于社区维护的 Anthropic PHP SDK 构建，要求 PHP 8.2+，通过 composer 安装。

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

- `Anthropic::` facade 覆盖 Messages/Models/Batches/Files/Completions
- `Anthropic::fake()` 测试替身，配合 Laravel 测试惯例
- 用量台账与每用户每日 token 预算强制限制
- `ThrottlesAnthropic` 队列中间件处理限流、过载与月度消费上限

## 适用场景

- 在 Laravel 应用中调用 Claude 完成消息、流式回复与工具调用
- 多租户场景按租户使用各自 Anthropic 密钥并分配 token 预算
- 用 fake 与事件断言测试 AI 调用逻辑
- 批处理任务以半价运行 Message Batches 并由队列轮询结果

## 场景标签

 · 领域:开发框架/LLM接入

## 证据(README 行号)

> L11: The Claude companion for Laravel. It puts the Anthropic API behind an `Anthropic::` facade, the Claude-specific par
> L56: **Full Anthropic API coverage.** Messages, streaming, tool use, extended thinking, web search, code execution, cita

## 星数曲线

```mermaid
xychart-beta
    title "mozex/anthropic-laravel 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-13", "2026-12-06"]
    y-axis "stars" 73 --> 76
    line [74, 75, 75]
```

2026-11-06 74 → 2026-12-06 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bf73e58338c1` · [字段定义](../../DATASET.md)*
