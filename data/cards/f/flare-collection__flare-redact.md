# flare-collection/flare-redact

⭐ 56 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/flare-collection/flare-redact) · [官网](https://flare-collection.github.io/flare-redact/) · 组织维护

**给开发者从日志、LLM 提示与提交中屏蔽密钥与 PII 的库**

Node.js/TypeScript 脱敏库：按值而非字段名检测 156 类密钥与 PII（含校验和验证、24 种语言的证件号格式），覆盖日志（pino/winston/console）、Sentry、LLM 提示（占位符替换并在响应中还原）与 pre-commit/CI 扫描。零依赖，提供 --import 无代码接入、shadow 模式预览、SARIF 输出，另有 Python/Go/Rust/Java/.NET 引擎与 WASM 过滤器。README 自述检测为 best-effort，散文中人名靠规则而非模型识别，合规使用前需阅读安全边界文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 156 个按值检测的探测器，含校验和验证，支持 24 种语言格式
- wrapOpenAI/wrapAnthropic/Vercel AI SDK 中间件：模型只见占位符，应用收到还原值
- node --import 无代码接入 console 全量脱敏；shadow 模式预览脱敏效果
- pre-commit 钩子只扫描新增行，CI 扫描输出 SARIF

## 适用场景

- 防止会话令牌和邮箱进入日志聚合器与错误追踪系统
- 调用 OpenAI/Anthropic API 时阻止客户 PII 随提示词外发
- 在提交与 CI 阶段拦截新引入的密钥
- 清理随代码提交的测试快照、cassette 与 HAR 文件

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Keep secrets and personal data out of your logs, Sentry, LLM prompts and commits.
> L44: - 🤖 **Private LLM calls.** Wrap the OpenAI or Anthropic client, or add one
> L56: - 🪶 **Zero dependencies.** Node 20+, browsers, edge runtimes, Bun and Deno;

## 星数曲线

```mermaid
xychart-beta
    title "flare-collection/flare-redact 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-09"]
    y-axis "stars" 51 --> 57
    line [52, 53, 54, 55, 56, 56]
```

2026-11-10 52 → 2026-12-09 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ee39cee7aef1` · [字段定义](../../DATASET.md)*
