# flare-collection/flare-redact

⭐ 57 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/flare-collection/flare-redact) · [官网](https://flare-collection.github.io/flare-redact/) · 组织维护

**帮开发者在日志/Sentry/LLM 提示/提交中屏蔽密钥与 PII**

运行于进程内的 Node.js/TypeScript 脱敏库，按值而非字段名检测敏感信息：156 个检测器覆盖 API key、JWT、银行卡、IBAN、邮箱与多国身份证件，24 种语言的密钥词汇与证件格式。提供 console 零改动接入（--import register）、pino/winston/Sentry/OpenTelemetry 中间件、OpenAI/Anthropic 客户端包装与 Vercel AI SDK 中间件、面向 Claude Code/Codex 的本地网关、pre-commit 钩子与 CI 扫描（SARIF 输出）。零依赖，Node 20+、浏览器、edge、Bun、Deno 均可运行，另有 Python/Go/Rust/Java/.NET 引擎。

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

- 156 个值检测器，带校验和验证；24 种语言密钥词汇与证件格式
- node --import flare-redact/register 零代码改动脱敏全部 console 输出
- 包装 OpenAI/Anthropic 客户端：模型见占位符、应用取回真实值，支持流式
- pre-commit 钩子只扫描新增行，CI 扫描输出 SARIF

## 适用场景

- 把敏感数据挡在 OpenAI/Anthropic API 请求之外
- 日志与 Sentry 事件离开进程前完成脱敏
- 防止开发者把密钥提交进 git 仓库
- 让 Claude Code/Codex 读到的文件密钥以占位符发出

## 场景标签

 · 领域:开发者工具/数据隐私（DLP）

## 证据(README 行号)

> L5:  Keep secrets and personal data out of your logs, Sentry, LLM prompts and commits.
> L30: It runs in your process with no model, no service and no dependencies, which
> L113: ### LLM prompts

## 星数曲线

```mermaid
xychart-beta
    title "flare-collection/flare-redact 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-18", "2026-12-24"]
    y-axis "stars" 52 --> 58
    line [53, 54, 55, 56, 57, 57]
```

2026-11-25 53 → 2026-12-24 57（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d5bde81916c6` · [字段定义](../../DATASET.md)*
