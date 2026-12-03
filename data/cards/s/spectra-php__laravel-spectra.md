# spectra-php/laravel-spectra

⭐ 46 · PHP · MIT · 推送 2026-12-01 · [GitHub](https://github.com/spectra-php/laravel-spectra) · [官网](https://spectraphp.com) · 个人维护

**Laravel 应用的 AI/LLM 调用观测与成本预算工具**

以 Laravel 包形式提供的 AI 调用可观测层：自动跟踪对多家 LLM 服务的请求，计算 token 与媒体成本，按用户执行预算限制，并提供实时仪表盘（概览、请求详情、追踪、时间线、对话、错误、提示词、数据集、评测、playground 等页面），支持 OpenTelemetry 导出。4.0 版新增评分、告警、脱敏、载荷采样、提示词版本、工具 span、错误分组、评审队列与评测功能。多数应用运行一次 `php artisan spectra:install` 即可完成安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动跟踪 OpenAI/Anthropic/Gemini/Mistral 等服务的请求
- 计算 token 与媒体成本，并按用户执行预算限制
- 内置实时仪表盘与 OpenTelemetry 导出
- 4.0 提供评测、playground、评审队列、脱敏与告警

## 适用场景

- 在 Laravel 应用中查看每次 AI 调用的成本与追踪链路
- 为不同用户设置并执行 LLM 使用预算
- 通过数据集与 playground 测试和评审提示词

## 场景标签

`LLM 可观测性` `模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L14: AI observability like Langfuse and LangSmith, right inside your Laravel app.
> L17:  A tour of the dashboard, one screen at a time: the overview, requests, request details, traces, the trace timeline
> L27: Spectra 4.0 adds scores, alerts, redaction, payload sampling, prompt versions, tool spans, error grouping, review q

## 星数曲线

```mermaid
xychart-beta
    title "spectra-php/laravel-spectra 星数(近 14 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 19 --> 48
    line [21, 22, 21, 27, 28, 30, 31, 41, 42, 43, 44, 45, 46, 46]
```

2026-10-31 21 → 2026-12-03 46（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d2ccf5c53dda` · [字段定义](../../DATASET.md)*
