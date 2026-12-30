# warrenboswell/laravel-ai-guardrails

⭐ 14 · PHP · MIT · 推送 2026-12-21 · [GitHub](https://github.com/warrenboswell/laravel-ai-guardrails) · [官网](https://boswell.dev/laravel-ai-guardrails) · 个人维护

**为 Laravel AI/LLM 工作流提供确定性 PHP 校验与安全护栏的库**

面向 Laravel 的 PHP 安全层，围绕 AI 调用部署 9 个护栏：发送前遮蔽 PII 与密钥、清洗提示词边界标签、校验发票算术、剔除幻觉数据库 ID、强制目录过滤边界、锁定费率报价、审计外链与 SSRF、校验 RAG 引用逐字出现、约束状态机转移。与 laravel/ai、prism-php/prism、openai-php/laravel 或原始 HTTP 搭配使用，纯 PHP 运行无需 AI API key，检测失败时可生成重试提示或返回 422。要求 PHP 8.2+ 与 Laravel 11/12/13。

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

- 9 个确定性护栏覆盖出站脱敏、算术审计、URL/SSRF 防火墙与引用校验
- PII 遮蔽生成可逆占位符，支持 US/EU 多国证件格式与自定义正则检测器
- 可选自托管 NER/GLiNER 二次 PII 检测，默认纯 PHP 本地运行零网络 I/O
- 失败输出可经 ->toRetryPrompt() 自我纠正

## 适用场景

- 调用外部 LLM 前遮蔽邮件、银行卡、API 密钥等敏感信息
- 校验 AI 抽取的发票与收据金额算术是否一致
- 防止 RAG 引用出现编造的来源 ID 或非逐字引文
- 为 AI 生成的 Markdown 回复拦截 SSRF 与外泄链接

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: **Deterministic PHP verification & security guardrails for Laravel AI & LLM workflows.**
> L15: `warrenboswell/laravel-ai-guardrails` is a **zero-bloat, provider-agnostic PHP safety layer** that sits around your

## 星数曲线

```mermaid
xychart-beta
    title "warrenboswell/laravel-ai-guardrails 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-16", "2026-12-17", "2026-12-30"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-06 12 → 2026-12-30 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `524bb9529be0` · [字段定义](../../DATASET.md)*
