# anthropics/honeytokens

⭐ 102 · Rust · Apache-2.0 · 推送 2026-09-29 · [GitHub](https://github.com/anthropics/honeytokens) · 组织维护

**为 Claude 推理 hooks 提供蜜罐令牌拦截的参考服务器**

一个约 400 行的 Rust 单文件服务器，对接 Anthropic 的 Inference hooks API：Anthropic 在模型看到请求前推送其转录文本，若命中用户提供的令牌列表则返回 deny 阻断请求，否则返回 allow。用于蜜罐令牌机制：在 agent 不应访问之处布置假密钥，一旦出现在请求中即拦截。使用 Standard Webhooks 签名校验，支持通过 HONEYTOKENS_SECRET/THREADS 与监听地址配置，需 Caddy/nginx 等做 TLS 终结并按 Anthropic 地址段设白名单。README 声明为参考实现，不维护且不接受贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 对接 Claude Inference hooks，逐请求检查转录并返回 allow/deny 裁决
- 约 400 行 Rust 单文件，五个依赖、无异步运行时
- 支持密钥轮换期双签名密钥与 --no-echo-token 选项
- 内置 cargo test 测试

## 适用场景

- 为使用 Claude Code 的组织部署蜜罐令牌检测 agent 越权读取
- 在 Inference hooks 的 Enforce verdicts 模式下阻断含假密钥的推理请求
- 作为审计友好的 hooks 服务器参考实现阅读源码

## 场景标签

 · 领域:AI 安全/推理请求治理

## 证据(README 行号)

> L5: honeytokens is a small server for Claude's
> L8: inference request before the model sees it. If the transcript contains any
> L9: string from a list you provide, honeytokens answers `deny` and the request is

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/honeytokens 星数(近 21 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 107
    line [21, 44, 53, 63, 66, 67, 69, 70, 71, 72, 82, 88, 90, 91, 92, 93, 94, 96, 99, 100, 100]
```

2026-12-05 21 → 2027-01-02 100（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `604f7f03ad86` · [字段定义](../../DATASET.md)*
