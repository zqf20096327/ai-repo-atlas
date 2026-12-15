# BaaRai/ARTEX

⭐ 40,541 · Go · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/BaaRai/ARTEX) · 个人维护

**自托管多 Agent 自主渗透测试平台：发现绑定证据**

ARTEX 是自托管、LLM 驱动的渗透测试平台：planner 将目标分解为 intent，worker 调用真实工具执行并写回资产图与探索图两张关联图结构；每条发现可绑定捕获的请求/响应证据，自主动作经作用域规则、审批门与预算约束。单 Go 二进制内嵌 Next.js UI，后端 PostgreSQL，经 Docker Compose 部署，支持多 LLM 配置轮换与故障转移。另提供 MITM 录制代理、浏览器流量捕获扩展与共享浏览器接管机制。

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

- 双图架构：共享资产图 + 每任务探索图，锚点互链
- 录制 MITM 代理与浏览器扩展捕获真实流量作为发现证据
- 人机协同审批、argv 前缀规则、作用域/拒绝门与 token/回合预算
- 多 LLM worker 轮换与任务级故障转移

## 适用场景

- 对授权目标执行自主渗透测试并留存可复核证据
- 漏洞复测：retester agent 重跑发现并记录是否可复现
- 人机协同场景下审批 Agent 的关键动作与拦截请求
- 按资产覆盖图追踪测试进度与盲区

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L7: Self-hosted multi-agent offensive security. A planner explores, workers run real tools,
> L21: ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
> L152: The **planner** reads the exploration graph, judges goals, and dispatches intents only when there

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 21 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 10861 --> 43239
    line [13559, 14911, 16082, 17763, 20672, 22190, 23469, 24536, 25654, 27159, 29252, 30746, 32172, 32803, 33389, 34253, 35814, 37080, 38323, 39462, 40541]
```

2026-11-21 13,559 → 2026-12-15 40,541（+26,982）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2185701d8815` · [字段定义](../../DATASET.md)*
