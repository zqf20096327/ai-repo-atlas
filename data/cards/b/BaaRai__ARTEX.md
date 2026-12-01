# BaaRai/ARTEX

⭐ 25,654 · Go · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/BaaRai/ARTEX) · 组织维护

**自托管 LLM 多智能体渗透测试平台，产出带证据的发现**

ARTEX 是自托管、LLM 驱动的渗透测试平台：planner 将目标拆解为 intent，worker 调用真实工具执行并回写结果，形成闭环推进。核心机制包括资产图与探索图的双图架构（由 anchor 关联）、录制式 MITM 代理与浏览器扩展将请求/响应证据绑定到发现、以及范围/审批门与 token 预算等约束控制。单个 Go 二进制内嵌 Next.js UI，依赖 PostgreSQL；人机协同审批与漏洞复测 agent 支持验证生命周期。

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

- planner/worker 闭环：目标分解、intent 分发、结果回写双图
- MITM 代理与浏览器扩展捕获流量，发现绑定请求/响应证据
- 人工审批门、argv 前缀规则、scope/deny 门与 token/轮次预算
- 模型无关：支持 OpenAI 兼容端点或本地 Ollama，多 LLM worker 轮换

## 适用场景

- 对授权范围内的目标做自主渗透测试并留存证据链
- 漏洞发现后自动复测并标记是否修复
- 多 LLM 供应商间做 worker 轮换与故障转移
- 赏金测试中记录每次验证请求/响应用作证明材料

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L20: ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
> L34: - **Self-hosted and model-agnostic.** One Go binary with the Next.js UI embedded, PostgreSQL,
> L143: The **planner** reads the exploration graph, judges goals, and dispatches intents only when there

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 12350 --> 26863
    line [13559, 14911, 16082, 17763, 20672, 22190, 23469, 24536, 25654, 25654]
```

2026-11-21 13,559 → 2026-12-01 25,654（+12,095）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a803ec8a8173` · [字段定义](../../DATASET.md)*
