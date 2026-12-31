# izzoa/polyrouter

⭐ 26 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/izzoa/polyrouter) · [官网](https://polyrouter.app) · 组织维护

**自托管 LLM 路由网关：统一端点、回退、预算管控**

部署在 AI agent 与各 LLM 提供方之间的自托管路由网关：agent 只需一个端点和一个 key，产品负责选模型、提供方失败时回退、强制预算并记录每条请求成本。兼容 OpenAI 与 Anthropic 两套协议并可跨协议转译；默认仅存储元数据，不存 prompt 与响应体。预算通过 Redis 原子计数器跨实例执行；成本记录带价格快照、不可改写。以 Docker Compose 一容器方式部署，首个注册账号为管理员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI /v1 与 Anthropic /v1/messages 双协议兼容，跨协议请求转译
- 显式优先路由 + 回退链，首 token 前回退、之后模型锁定不静默切换
- 日/周/月、全局或按 agent 的预算阻断（Redis 原子计数器）
- 仅元数据存储 + 不可变价格快照成本记录

## 适用场景

- 为多个 agent 提供统一的 LLM 接入端点和统一计费视图
- 按团队/agent 设置花销预算并在超限时阻断请求
- 自托管环境下聚合自己的 API key，不经过第三方代理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4:  A self-hostable LLM router / gateway: OpenAI- and Anthropic-compatible, explicit-first
> L23: polyrouter sits between your AI agents and your LLM providers. Agents use **one** endpoint
> L88: - **Explicit-first routing.** A named model always works. Optional extras: tier headers,

## 星数曲线

```mermaid
xychart-beta
    title "izzoa/polyrouter 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-31"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-02 25 → 2026-12-31 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d08e963d065d` · [字段定义](../../DATASET.md)*
