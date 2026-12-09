# yanstd888/node2mint

⭐ 92 · TypeScript · MIT · 推送 2026-11-13 · [GitHub](https://github.com/yanstd888/node2mint) · 个人维护

**自托管 AI 数字商品市场与 OpenAI 兼容 Go API 网关**

以 Next.js 15 + Go 1.22 + PostgreSQL 16 + Redis 7 构建的自托管全栈平台，整合数字商品市场、代币计费引擎与 OpenAI 兼容 API 网关。网关提供 /v1/chat/completions 端点，上游为 OpenAI、Anthropic 及自定义端点，带健康检查与熔断故障转移；余额增减使用行级锁事务。市场模块含托管结算、订单退款、卖家店铺管理，支付支持 Stripe、DOKU、QRIS、银行转账与可选 TRC-20 USDT。内置推荐返佣系统、50+ 前端模板、英/印尼双语界面与 Telegram 通知。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 /v1/chat/completions 网关，上游健康检查与熔断故障转移
- PostgreSQL 行级锁原子账本，防余额负数与重复扣款
- 市场托管结算与推荐/返佣引擎
- Stripe、DOKU、QRIS、银行转账及可选 TRC-20 USDT 支付

## 适用场景

- 自托管转售 AI 模型访问并按代币计费
- 出售提示词、微调模型、数据集等数字商品
- 面向印尼本地渠道收取代币充值费用
- 为团队或客户提供统一 API 网关与用量配额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Self-hosted AI marketplace, token billing engine, and OpenAI-compatible API gateway with atomic ledger balances, pr
> L40: * 🔄 **Automated Provider Failover:** Outbound AI chat completions automatically route through active upstream provi
> L172: |`POST`|`/v1/chat/completions`|Bearer API Key|OpenAI-compatible chat completions with failover|

## 星数曲线

```mermaid
xychart-beta
    title "yanstd888/node2mint 星数(近 18 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 26 --> 99
    line [32, 37, 59, 69, 68, 67, 66, 65, 64, 65, 64, 70, 85, 87, 92, 93, 92, 92]
```

2026-11-10 32 → 2026-12-09 92（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b10e9e0777c6` · [字段定义](../../DATASET.md)*
