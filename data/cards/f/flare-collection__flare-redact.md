# flare-collection/flare-redact

⭐ 57 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/flare-collection/flare-redact) · [官网](https://flare-collection.github.io/flare-redact/) · 个人维护

**面向 Node/TS 开发者的密钥与 PII 脱敏库**

flare-redact 是一个零依赖的 Node.js/TypeScript 脱敏库，按值内容（而非字段名）识别并掩码 API 密钥、令牌、卡号、邮箱、国家身份证号等，内置 156 个检测器、覆盖 24 种语言的密钥词汇与证件格式，带校验和验证。提供 console 自动脱敏、pino/winston/Sentry/Express/fetch 集成、OpenAI 与 Anthropic 客户端包装（模型见占位符、应用取回真实值，支持流式）、pre-commit 与 CI 扫描（SARIF 输出），另有 Python/Go/Rust/Java/.NET 引擎运行同一检测器规范。README 声明检测为 best-effort，人名靠规则而非训练模型识别。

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

- 156 个按值检测器，含校验和验证，覆盖 24 种语言
- node --import 注册后自动脱敏全部 console 输出，无需改代码
- 包装 OpenAI/Anthropic 客户端与 Vercel AI SDK 中间件，LLM 请求脱敏且占位符跨轮稳定
- pre-commit 钩子与 GitHub Actions CI 扫描，SARIF 输出

## 适用场景

- 把日志、错误追踪和 Sentry 事件里的密钥与用户 PII 掩码后再出进程
- 调用 OpenAI/Anthropic API 前把客户敏感数据替换成占位符
- 在提交与 CI 阶段扫描新增代码行防止密钥入库
- 清理测试 cassette、HAR 文件与快照中的敏感值

## 场景标签

 · 领域:开发者工具/数据隐私与安全

## 证据(README 行号)

> L5:  Keep secrets and personal data out of your logs, Sentry, LLM prompts and commits.
> L44: - 🤖 **Private LLM calls.** Wrap the OpenAI or Anthropic client, or add one
> L56: - 🪶 **Zero dependencies.** Node 20+, browsers, edge runtimes, Bun and Deno;

## 星数曲线

```mermaid
xychart-beta
    title "flare-collection/flare-redact 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-18", "2026-12-23"]
    y-axis "stars" 52 --> 58
    line [53, 54, 55, 56, 57, 57]
```

2026-11-24 53 → 2026-12-23 57（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6c950ce9d26e` · [字段定义](../../DATASET.md)*
