# flare-collection/flare-redact

⭐ 56 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/flare-collection/flare-redact) · [官网](https://flare-collection.github.io/flare-redact/) · 个人维护

**面向 Node 开发者的日志/LLM 提示词敏感值脱敏库**

以读取值而非字段名的方式检测并掩码密钥与个人数据，内置 154 个检测器、24 种语言的密钥词汇与证件格式，校验和验证。可通过 register 标志拦截全部 console 输出、包装 OpenAI/Anthropic 客户端、为 Vercel AI SDK 加中间件，并集成 pino、winston、Sentry、Express 等；另提供 pre-commit 钩子、CI 扫描（SARIF）、GitHub Action 以及 Python/Go/Rust/Java/.NET 引擎。零依赖，需 Node 20+。FAQ 明示检测为尽力而为，不能保证捕获一切。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 154 个检测器，按值检测并对含校验和的格式做校验，覆盖 24 种语言
- node --import register 方式无需改代码即可拦截全部 console.* 输出
- 包装 OpenAI/Anthropic 客户端或 Vercel AI SDK 中间件，模型只见占位符、应用拿回真实值
- pre-commit 钩子仅扫描新增行，CI 扫描输出 SARIF

## 适用场景

- 防止日志和错误追踪中泄露会话令牌、密钥、卡号
- 调用 OpenAI/Claude API 前把客户敏感数据替换为占位符
- 在提交与 CI 阶段拦截新引入的密钥
- 清洗随代码提交的测试快照、HAR 文件与录像

## 场景标签

 · 领域:数据安全/隐私保护

## 证据(README 行号)

> L5:  Keep secrets and personal data out of your logs, Sentry, LLM prompts and commits.
> L44: - 🤖 **Private LLM calls.** Wrap the OpenAI or Anthropic client, or add one
> L260: MIT © Umud Hasanli

## 星数曲线

```mermaid
xychart-beta
    title "flare-collection/flare-redact 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-01"]
    y-axis "stars" 51 --> 57
    line [52, 53, 54, 55, 56, 56]
```

2026-10-29 52 → 2026-12-01 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `eb784bf80633` · [字段定义](../../DATASET.md)*
