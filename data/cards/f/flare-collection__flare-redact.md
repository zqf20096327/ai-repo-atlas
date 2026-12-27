# flare-collection/flare-redact

⭐ 57 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/flare-collection/flare-redact) · [官网](https://flare-collection.github.io/flare-redact/) · 组织维护

**给开发者把密钥和 PII 从日志与 LLM 请求中脱敏的库**

flare-redact 是 Node.js/TypeScript 脱敏库，按值而非字段名识别 API key、token、卡号、邮箱、证件号等敏感内容，提供 157 个检测器、24 种语言的规则与校验。零依赖、进程内运行、无模型调用。接入点覆盖 console/pino/winston 日志、OpenAI 与 Anthropic 客户端包装、Vercel AI SDK 与 LangChain 中间件、Sentry、pre-commit/GitHub Actions 扫描、测试录制文件，并提供面向 Claude Code/Codex 的本地网关。同一检测规格有 Python/Go/Rust/Java/.NET 引擎并共享一致性测试集。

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

- 157 个按值检测的敏感信息检测器，含 checksum 校验，24 种语言规则
- node --import 方式零代码修改脱敏全部 console 输出
- 包装 OpenAI/Anthropic 客户端与 Vercel AI SDK 中间件，模型只见占位符、应用还原真实值
- pre-commit 钩子与 CI 扫描（SARIF 输出），GitHub Actions 标注 PR 中的发现项

## 适用场景

- 在日志和错误追踪中阻止 token、密码、卡号泄漏
- 调用 OpenAI/Claude 前把客户 PII 替换为占位符再还原回复
- 提交代码前扫描新增行中的密钥
- 让 Claude Code/Codex 等编码 agent 通过网关脱敏后访问模型

## 场景标签

 · 领域:开发者工具/数据安全

## 证据(README 行号)

> L5:  Keep secrets and personal data out of your logs, Sentry, LLM prompts and commits.
> L49: - 🤖 **Private LLM calls.** Wrap the OpenAI or Anthropic client, or add one
> L61: - 🪶 **Zero dependencies.** Node 20+, browsers, edge runtimes, Bun and Deno;

## 星数曲线

```mermaid
xychart-beta
    title "flare-collection/flare-redact 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-18", "2026-12-27"]
    y-axis "stars" 54 --> 58
    line [55, 56, 57, 57]
```

2026-11-28 55 → 2026-12-27 57（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6f318c97b975` · [字段定义](../../DATASET.md)*
