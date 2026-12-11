# pasekahq/quota-balancer

⭐ 3 · Rust · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/pasekahq/quota-balancer) · 组织维护

**为编码 agent 订阅做配额预调度与可选模型网关的工具**

面向在自己订阅上运行编码 agent 的用户：在编排器启动 agent 前，通过本地 unix socket 回答“用哪个供应商、哪个模型、哪个登录还有配额”，持有短租约避免并行任务挤占同一配额窗口，并区分限速与耗尽、优先消耗即将重置的配额。默认模式下 agent 直接与供应商通信、守护进程不经手模型流量；另提供可选网关角色，代管 OAuth 令牌与 API key 并转发请求。单一静态二进制、四角色、无遥测、AGPL-3.0-only，当前为 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 微秒级配额预调度：spend-before-reset、按角色预留、dead 与限速区分
- 可选网关支持 Anthropic Messages 与 OpenAI Responses API（OAuth 登录或 API key）
- 单一静态 musl 二进制 ≤4 MiB、状态驻内存、无遥测
- systemd 加固模板（DynamicUser、私有网络、16 MB 内存上限）

## 适用场景

- 多订阅并行跑编码 agent，避免启动后才撞限
- 为编排器分配可用的供应商登录与模型
- 按 API key 路由批处理请求并管理回退链

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: adapters of its own can instead send its model requests through the optional `qb gateway` role:
> L20: the gateway serves logins of the Anthropic Messages API, by OAuth token or API key, and of the
> L7: A small pre-flight scheduler for people who run coding agents on their own subscriptions.

## 星数曲线

```mermaid
xychart-beta
    title "pasekahq/quota-balancer 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `025f4c1b6d04` · [字段定义](../../DATASET.md)*
