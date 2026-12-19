# flare-collection/flare-redact

⭐ 57 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/flare-collection/flare-redact) · [官网](https://flare-collection.github.io/flare-redact/) · 个人维护

**让开发者在日志、Sentry、LLM 提示与提交中拦截密钥与个人数据**

Node.js/TypeScript 脱敏库，按值而非字段名检测敏感信息：内置 156 种检测器（API key、JWT、卡号、IBAN、邮箱、各国证件号，支持校验位验证）覆盖 24 种语言词汇与格式。可通过 --import 无改代码拦截全部 console 输出，提供 pino/winston/Sentry 集成、OpenAI/Anthropic 客户端包装与 Vercel AI SDK 中间件（模型只见占位符，应用拿回原值，支持流式）、pre-commit 钩子与 SARIF 格式 CI 扫描。零依赖，需 Node 20+，另提供浏览器 lite 版及 Python/Go/Rust/Java/.NET 同规格引擎。FAQ 声明检测为 best-effort，人名靠规则而非模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 156 种按值检测器，覆盖 24 种语言的密钥词汇与证件号格式
- 包装 OpenAI/Anthropic 客户端与 Vercel AI SDK 中间件，提示词脱敏且支持流式回填原值
- pre-commit 钩子只扫描新增行，CI 扫描输出 SARIF
- 零依赖，支持 Node 20+/浏览器/edge/Bun/Deno，另有 Python/Go/Rust/Java/.NET 引擎

## 适用场景

- 防止会话令牌、密钥随日志进入日志聚合器与错误追踪系统
- 向 OpenAI/Claude 发送请求前把客户 PII 替换为占位符
- 在提交与 CI 阶段扫描并标注代码中的密钥泄漏
- 清理测试快照、HAR 文件与录像 cassette 中的敏感数据

## 场景标签

 · 领域:开发者工具/数据隐私

## 证据(README 行号)

> L5:  Keep secrets and personal data out of your logs, Sentry, LLM prompts and commits.
> L44: - 🤖 **Private LLM calls.** Wrap the OpenAI or Anthropic client, or add one
> L238: It runs in your process with no model and no network call, and its patterns are

## 星数曲线

```mermaid
xychart-beta
    title "flare-collection/flare-redact 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-18", "2026-12-19"]
    y-axis "stars" 51 --> 58
    line [52, 53, 54, 55, 56, 57, 57]
```

2026-11-20 52 → 2026-12-19 57（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fae9e1cab84c` · [字段定义](../../DATASET.md)*
