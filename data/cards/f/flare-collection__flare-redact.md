# flare-collection/flare-redact

⭐ 57 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/flare-collection/flare-redact) · [官网](https://flare-collection.github.io/flare-redact/) · 组织维护

**为日志、LLM 提示与提交做密钥/PII 脱敏的多语言库**

在进程内对日志、错误上报、LLM 提示与 git 提交做敏感值脱敏的库：除按字段名过滤外还检测字段值本身，157 个检测器覆盖 API key、JWT、银行卡、邮箱、证件号等，默认启用 103 个，支持 24 种语言的密钥词表与证件格式。占位符可逆，应用可在回复中还原真实值；提供 shadow 模式预览、预设目标（logs/llm/gdpr/strict）、本地网关与 Fluent Bit WASM 过滤器等无代码改动接入方式。核心无依赖，不经网络调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 157 个检测器（默认启用 103 个），含校验位测试，覆盖 24 种语言
- 占位符可逆还原（restore），流式场景同样适用
- 六语言引擎（JS/TS/Python/Go/Rust/Java/.NET）跑同一检测器规范与一致性测试
- 本地网关为 Claude Code/Codex 类 agent 提供脱敏代理，保持占位符跨轮一致以兼容提示缓存

## 适用场景

- 在 Node.js 日志中拦截 API key、邮箱与卡号后再输出
- 调用 OpenAI/Anthropic 前把客户 PII 换成占位符，回复中还原
- CI/pre-commit 中扫描提交新增行并阻止敏感值入库
- 给编码类 agent 挂网关，避免源码密钥发给模型供应商

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Keep secrets and personal data out of your logs, Sentry, LLM prompts and commits.
> L77: - **No model, no service, no network call.** `import` or `require`, and a 44 KB
> L117: |**LLM calls**|OpenAI Anthropic Vercel AI SDK LangChain MCP|

## 星数曲线

```mermaid
xychart-beta
    title "flare-collection/flare-redact 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-18", "2027-01-02"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-12-04 56 → 2027-01-02 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c5363b30e8a9` · [字段定义](../../DATASET.md)*
