# BaaRai/ARTEX

⭐ 29,252 · Go · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/BaaRai/ARTEX) · 个人维护

**自托管多 agent 自主渗透测试平台，发现附带证据**

ARTEX 是一个自托管、LLM 驱动的渗透测试平台：规划器将目标分解为意图，worker 用真实工具执行并回写结果，形成闭环推进直至目标被证实。机制上采用资产图+探索图双图架构并以锚点关联，每次发现可绑定捕获的 HTTP 请求/响应作为证据；所有自主动作经过范围规则、审批门与预算约束。单 Go 二进制内嵌 Next.js UI，依赖 PostgreSQL，通过 Docker Compose 三条命令部署。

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

- 双图架构（资产图+探索图）通过锚点关联，支撑测试覆盖统计
- 录制型 MITM 代理与浏览器扩展将发现绑定到真实请求/响应证据
- 人工审批门、argv 前缀规则、scope/deny 门与 token/轮次预算控制自主行为
- 多 provider worker 轮换与任务级故障转移

## 适用场景

- 对授权范围内的资产做自主渗透测试并留存证据链
- bug bounty 项目中对目标做持续探索与漏洞复测
- 需要人工介入审批每一步工具调用的安全测试

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L20: ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
> L26: - **It explores, it doesn't chat.** Goal decomposition, intent dispatch, worker execution and

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 11990 --> 30821
    line [13559, 14911, 16082, 17763, 20672, 22190, 23469, 24536, 25654, 27159, 29252]
```

2026-11-21 13,559 → 2026-12-03 29,252（+15,693）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d4f509fad96c` · [字段定义](../../DATASET.md)*
