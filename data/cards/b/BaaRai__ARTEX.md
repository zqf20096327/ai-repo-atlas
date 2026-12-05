# BaaRai/ARTEX

⭐ 32,172 · Go · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/BaaRai/ARTEX) · 组织维护

**自托管多 Agent 自主渗透测试平台，发现绑定证据**

LLM 驱动的自托管渗透测试平台：planner 将目标拆解为 intent，worker 调用真实工具执行并写回资产图与探索图两张关联图，发现可绑定捕获的请求/响应作为证据。提供 MITM 流量录制、浏览器扩展捕获、人工审批门、argv 前缀规则、scope/deny 门与 token/turn 预算等约束机制，含漏洞复测循环与报告导出。Go 单二进制内嵌 Next.js UI，依赖 PostgreSQL，Docker Compose 部署，兼容 Anthropic/OpenAI 端点与本地 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双图架构：资产图与探索图通过 anchor 关联，形成审计链
- MITM 代理与浏览器扩展捕获真实流量作为发现证据
- 人工审批门、argv 前缀规则、scope/deny 门与预算控制
- 多 provider worker 轮换与 failover 机制

## 适用场景

- 对授权目标执行自主渗透测试并保留可复核证据
- 通过审批门与预算控制 Agent 的攻击行为
- 对漏洞发现进行复测并自动更新状态
- 多 LLM 端点间做 worker 轮换与故障切换

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L20: ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
> L21: a scanner: a planner splits a goal into intents, workers execute them with real tools, and the
> L34: - **Self-hosted and model-agnostic.** One Go binary with the Next.js UI embedded, PostgreSQL,

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 11698 --> 34033
    line [13559, 14911, 16082, 17763, 20672, 22190, 23469, 24536, 25654, 27159, 29252, 30746, 32172]
```

2026-11-21 13,559 → 2026-12-05 32,172（+18,613）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `371042a2816d` · [字段定义](../../DATASET.md)*
