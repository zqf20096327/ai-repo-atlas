# warrenboswell/laravel-ai-guardrails

⭐ 14 · PHP · MIT · 推送 2026-12-14 · [GitHub](https://github.com/warrenboswell/laravel-ai-guardrails) · [官网](https://boswell.dev/laravel-ai-guardrails) · 个人维护

**面向 Laravel 开发者的确定性 AI 输入输出防护 PHP 包**

围绕 Laravel 应用中 AI 调用的纯 PHP 防护层：调用前做 PII/密钥脱敏与提示边界标签清洗，调用后校验发票算术、数据库 ID 真实性、目录过滤约束、引用逐字存在、URL/SSRF 风险与状态机迁移合法性，并提供 retry 自纠错循环与 Laravel 验证规则。要求 PHP 8.2+ 与 Laravel 11–13，通过 Composer 安装，全部防护为确定性 PHP 实现，无需 AI API key 即可运行。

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

- 9 个确定性 guard：PII 脱敏、提示边界清洗、算术审计、DB 落地、引用逐字校验等
- 可逆脱敏 token（[EMAIL_1] 等）支持调用后字符串/JSON 还原
- UrlGuard 拦截 Markdown 外泄信标、危险 scheme 与云元数据 SSRF 端点
- AiGuardrails::retry() 适配 laravel/ai、prism-php/prism、openai-php/laravel 或自定义闭包

## 适用场景

- 调用外部 LLM 前脱敏邮件、电话、银行卡与 API 密钥以满足 GDPR/PCI 要求
- 审计 AI 提取的美式/欧式发票金额与行项算术
- 校验 RAG 引用的 source_id 存在且引文逐字出现在源文档
- 限制 Agent 工具调用的状态迁移与退款金额上限

## 场景标签

 · 领域:LLM 基础设施/安全防护

## 证据(README 行号)

> L10: **Deterministic PHP verification & security guardrails for Laravel AI & LLM workflows.**
> L14: `warrenboswell/laravel-ai-guardrails` is a **zero-bloat, provider-agnostic PHP safety layer** that sits around your

## 星数曲线

```mermaid
xychart-beta
    title "warrenboswell/laravel-ai-guardrails 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-06 12 → 2026-12-21 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `aaed3ae327a2` · [字段定义](../../DATASET.md)*
