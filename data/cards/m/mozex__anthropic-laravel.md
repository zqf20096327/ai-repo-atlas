# mozex/anthropic-laravel

⭐ 75 · PHP · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mozex/anthropic-laravel) · [官网](https://mozex.dev/docs/anthropic-laravel) · 个人维护

**在 Laravel 中以 Facade 方式接入 Anthropic Claude API 的 PHP 包**

面向 Laravel 开发者的 Anthropic API 集成包：把 Messages、流式、工具调用、扩展思考、批处理、文件、token 计数等 API 能力封装到 `Anthropic::` Facade 之后。附带测试用 `Anthropic::fake()`、命名连接与按租户密钥、每次请求的事件分发、用量台账与每日 token 预算、队列重试中间件、`anthropic:doctor` 诊断命令与一条 `anthropic:install` 安装命令。基于社区维护的 Anthropic PHP SDK，与 laravel/ai 并存使用。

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

- Anthropic:: Facade 覆盖 Messages、流式、工具调用、扩展思考、批处理、文件与 token 计数
- Anthropic::fake() 测试替身与每次请求的事件分发
- 用量台账与按用户/功能计量的每日 token 预算
- ThrottlesAnthropic 队列中间件处理限流、过载与月度支出上限

## 适用场景

- 在 Laravel 应用中调用 Claude 生成回复并流式输出到浏览器
- 为多租户 SaaS 配置每租户独立的 API 密钥与用量预算
- 在测试中断言应用发出的 Claude 请求
- 用队列任务调用批处理接口并以半价批量处理请求

## 场景标签

 · 领域:LLM 基础设施/API 集成

## 证据(README 行号)

> L11: The Claude companion for Laravel. It puts the Anthropic API behind an `Anthropic::` facade, the Claude-specific par
> L58: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "mozex/anthropic-laravel 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-13", "2026-12-05"]
    y-axis "stars" 73 --> 76
    line [74, 75, 75]
```

2026-11-02 74 → 2026-12-05 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1d0cb021a310` · [字段定义](../../DATASET.md)*
