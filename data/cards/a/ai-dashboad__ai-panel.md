# ai-dashboad/ai-panel

⭐ 29 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ai-dashboad/ai-panel) · [官网](https://ai.dtok.io) · 个人维护 · 中文 README

**自托管 AI API 网关：统一端点、密钥池与计费转售**

以 Go（Kratos）+ React 编写的自托管 AI API 网关，提供统一的 OpenAI/Anthropic 兼容端点，供 Claude Code、Cursor 及各类 SDK 接入。关键机制：上游密钥池（优先级分层、加权选择、健康探测、冷却与熔断）、首字节前的流式 429 故障转移、按请求 ID 幂等结算的预付费扣费、每客户独立 sk- 密钥与余额/限流。限制：不附带任何免费模型额度，上游密钥由用户自行提供；在线支付渠道已实现但未经真实账户验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 双协议兼容端点，支持 SSE 流式、工具调用与跨协议转换
- 上游密钥池：分层优先级、按密钥 RPM/日限额、冷却与提供商熔断，密钥静态加密
- 首字节前故障转移：429/5xx/超时/鉴权错误自动换下一个健康密钥
- 预付费计费：请求期余额冻结、按实际 token 幂等结算，含充值 SKU 与订单履约控制台

## 适用场景

- 为自己付费的上游 API 密钥搭建统一转售入口并向客户计费
- 为 Claude Code / Cursor / SDK 提供单一 base URL 与客户专属密钥
- 在密钥 429 或故障时自动切换，保证服务连续性
- 内网/离线环境通过离线包部署网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Self-hosted AI API gateway with per-user keys, prepaid balances and usage billing. MIT.
> L6:  A turnkey, open-source token relay store written in Go (Kratos) with a React + Ant Design console.
> L151: AI Panel is a **self-hosted token relay with everything you need to resell API access**. Apps, IDEs and SDKs talk 

## 星数曲线

```mermaid
xychart-beta
    title "ai-dashboad/ai-panel 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 11 --> 30
    line [12, 29]
```

2026-12-19 12 → 2026-12-20 29（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2e1cbfb453de` · [字段定义](../../DATASET.md)*
