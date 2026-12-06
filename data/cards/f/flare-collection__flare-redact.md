# flare-collection/flare-redact

⭐ 56 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/flare-collection/flare-redact) · [官网](https://flare-collection.github.io/flare-redact/) · 个人维护

**给开发者把日志/Sentry/LLM 提示中的密钥与 PII 脱敏的库**

npm 发布的 TypeScript 脱敏库，读取值本身而非字段名，内置 155 个检测器覆盖 API key、JWT、银行卡、IBAN、邮箱与多国身份证件，支持 24 种语言的密钥词表与证件格式，校验和可用处做校验。接入方式包括 console 包装、pino/winston/Sentry 集成、pre-commit 钩子与 SARIF 输出的 CI 扫描。LLM 场景提供 wrapOpenAI/wrapAnthropic 与 Vercel AI SDK 中间件：请求发出前替换为占位符，回复中还原真实值。零依赖，需 Node 20+，另提供 Python/Go/Rust/Java/.NET 引擎与浏览器 lite 版。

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

- 155 个值检测器，校验和验证，24 种语言词表与证件格式
- node --import 一行接入，拦截全部 console 输出，无需改代码
- wrapOpenAI/wrapAnthropic 与 AI SDK 中间件：LLM 请求出站前脱敏、回复还原，含流式
- pre-commit 只扫描新增行，CI 扫描输出 SARIF，shadow 模式预演

## 适用场景

- 防止会话 token、API key 泄入日志聚合器与错误追踪平台
- 把客户 PII 挡在发给 OpenAI/Claude 的请求之外
- 提交前与 CI 中拦截密钥入库
- 清理随代码提交的测试快照、HAR 文件中的敏感值

## 场景标签

 · 领域:安全/数据隐私

## 证据(README 行号)

> L5:  Keep secrets and personal data out of your logs, Sentry, LLM prompts and commits.
> L44: - 🤖 **Private LLM calls.** Wrap the OpenAI or Anthropic client, or add one
> L56: - 🪶 **Zero dependencies.** Node 20+, browsers, edge runtimes, Bun and Deno;

## 星数曲线

```mermaid
xychart-beta
    title "flare-collection/flare-redact 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-06"]
    y-axis "stars" 51 --> 57
    line [52, 53, 54, 55, 56, 56]
```

2026-11-06 52 → 2026-12-06 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3718502a714f` · [字段定义](../../DATASET.md)*
