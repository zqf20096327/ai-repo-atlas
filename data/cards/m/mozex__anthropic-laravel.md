# mozex/anthropic-laravel

⭐ 76 · PHP · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mozex/anthropic-laravel) · [官网](https://mozex.dev/docs/anthropic-laravel) · 个人维护

**Laravel 开发者接入 Anthropic Claude API 的集成包**

面向 Laravel 应用的 Anthropic API 集成包：将 Messages、流式、工具调用、批处理、token 计数等 API 能力封装到 `Anthropic::` 门面之后，提供命名连接与租户级 key、事件分发、测试 fake、用量台账与 token 预算限制、队列重试中间件及 artisan 诊断/安装命令。基于社区维护的 Anthropic PHP SDK 构建，与 laravel/ai 并存使用。要求 PHP 8.2+，通过 composer 安装。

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

- `Anthropic::` 门面覆盖完整 Anthropic API（消息/流式/工具/批处理/token 计数）
- `Anthropic::fake()` 测试替身与请求断言
- 用量台账与按用户/功能的 token 预算强制限制
- 命名连接、租户 key 与事件分发，可接入 Telescope/Nightwatch

## 适用场景

- 在 Laravel 应用中调用 Claude 生成内容并流式输出到浏览器
- 为多租户 SaaS 配置每租户独立的 API key 与用量预算
- 在测试中用 fake 替换真实 API 并断言请求内容
- 用队列批处理大规模 Claude 请求并按半价结算

## 场景标签

 · 领域:LLM 基础设施/API 集成

## 证据(README 行号)

> L11: The Claude companion for Laravel. It puts the Anthropic API behind an `Anthropic::` facade, the Claude-specific par
> L60: **Full Anthropic API coverage.** Messages, streaming, tool use, extended thinking, web search, code execution, cita

## 星数曲线

```mermaid
xychart-beta
    title "mozex/anthropic-laravel 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 74 --> 77
    line [75, 76, 76]
```

2026-12-04 75 → 2027-01-02 76（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `96494cd62709` · [字段定义](../../DATASET.md)*
