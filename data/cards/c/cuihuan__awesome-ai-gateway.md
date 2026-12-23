# cuihuan/awesome-ai-gateway

⭐ 172 · Python · CC0-1.0 · 推送 2026-12-22 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**面向开发者的 AI 网关选型清单与 9 章工作原理手册**

以决策树形式整理 280+ 个 AI 网关（托管型与自托管开源型），按路由、成本、可观测性、合规、缓存等需求给出建议入口；配套 9 章手册讲解网关工作与失效原理（协议兼容、故障转移、缓存经济学、虚拟密钥计量等），并用单元测试脚本复现成本基准、每日 CI 刷新 stars。声明无厂商赞助、无返利链接，采用 CC0 许可，提供英文与简体中文双语版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 280+ 网关的决策树选型，覆盖托管与自托管两类
- 9 章手册讲解网关原理与失效模式（缓存、计量、failover、MCP）
- 单元测试脚本复现成本基准，stars 经 CI 每日刷新
- 声明 CC0 许可、无厂商资金与返利链接

## 适用场景

- 我需要为多模型接入挑一个 AI 网关，按成本和合规需求快速决策
- 我想搞清楚网关是怎么处理路由、缓存和计量的
- 我想自己验证各网关的延迟和成本数据

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L20:  How this list works, in four steps: pick by requirement (routing, cost, observability, compliance, supply-chain, c
> L101: _The list tells you **which** gateway; these chapters teach you **how they work and why they fail** — same evidenc

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-23"]
    y-axis "stars" 157 --> 173
    line [158, 160, 161, 162, 163, 164, 165, 168, 169, 170, 171, 172, 172]
```

2026-11-24 158 → 2026-12-23 172（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `8cb5494bc3f5` · [字段定义](../../DATASET.md)*
