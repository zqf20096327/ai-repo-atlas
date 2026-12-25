# flare-collection/flare-redact

⭐ 57 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/flare-collection/flare-redact) · [官网](https://flare-collection.github.io/flare-redact/) · 组织维护

**给开发者用于在日志、Sentry、LLM 提示与提交前遮蔽密钥与 PII 的脱敏库**

Node.js/TypeScript 脱敏库，按值内容而非字段名检测：157 个检测器覆盖 API 密钥、JWT、卡号、IBAN、邮箱与多国证件号，支持校验和验证，提供 24 种语言的密钥词表与证件格式。可通过 --import 标志免改代码遮蔽全部 console 输出，或以 pino/winston/Sentry/Express/OTel 中间件接入；LLM 场景提供 wrapOpenAI/wrapAnthropic 包装与 Vercel AI SDK 中间件，模型只见占位符、应用收到还原后的真实值。零依赖，另提供 Python/Go/Rust/Java/.NET 引擎与 pre-commit/CI 扫描。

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

- 157 个检测器按值检测，含校验和验证，覆盖 24 种语言
- node --import 免改代码遮蔽所有 console 输出；shadow 模式先行观察
- wrapOpenAI/wrapAnthropic 与 Vercel AI SDK 中间件：LLM 看到占位符，应用拿回真实值，支持流式
- pre-commit 钩子与 GitHub Actions CI 扫描，SARIF 输出

## 适用场景

- 防止会话令牌和 API 密钥进入日志聚合与错误追踪
- 调用 OpenAI/Anthropic 前遮蔽客户 PII，回复中自动还原
- 在提交与 CI 阶段拦截新写入的密钥
- 清理测试 cassette、HAR 文件与快照中的敏感值

## 场景标签

 · 领域:开发者工具/隐私与安全

## 证据(README 行号)

> L5:  Keep secrets and personal data out of your logs, Sentry, LLM prompts and commits.
> L27: **flare-redact** looks at the values themselves, so the AWS key pasted into a
> L49: - 🤖 **Private LLM calls.** Wrap the OpenAI or Anthropic client, or add one

## 星数曲线

```mermaid
xychart-beta
    title "flare-collection/flare-redact 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-18", "2026-12-25"]
    y-axis "stars" 53 --> 58
    line [54, 55, 56, 57, 57]
```

2026-11-26 54 → 2026-12-25 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `97bf59314ef3` · [字段定义](../../DATASET.md)*
