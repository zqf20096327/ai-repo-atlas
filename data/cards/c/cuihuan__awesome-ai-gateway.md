# cuihuan/awesome-ai-gateway

⭐ 164 · Python · CC0-1.0 · 推送 2026-12-02 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**为工程师提供 240+ AI 网关的选型决策树与成本基准**

一份 AI 网关（AI Gateway）选型清单，覆盖 240+ 个托管与自托管开源网关（LiteLLM、OpenRouter、Portkey、Kong、Higress、new-api、Bifrost 等）。按路由、成本、可观测性、合规、缓存、K8s、MCP/agents 等需求组织决策树，附五轴评分、可复现成本基准（单元测试脚本计算、CI 每日刷新 stars）、8 章工作原理手册（兼容性、路由、可观测性、故障转移、缓存经济学、计量、MCP），并追踪 2026 年该领域的整合动态。CC0 许可、双语、声明无厂商赞助；标注部分数据集的复核已逾期。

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

- 240+ 网关的需求导向决策树，按成本/合规/自托管等分支推荐
- 可复现成本基准：同一 100K-token 报告在不同模型间存在 106 倍价差
- 8 章手册讲解网关工作原理与失效模式，每条结论附日期化证据
- 2026 年行业整合追踪（归档、收购事件表）与独立延迟实测数据

## 适用场景

- 我要自托管一个多模型接入网关，需要按功能与开销挑选
- 我想降低 Claude Code / Cursor 的账单，需要知道哪些路由方案兼容
- 我关心提示词数据的留存与训练政策，需要对照数据保留矩阵选网关
- 我需要了解 AI 网关领域 2026 年的归档与收购动态

## 场景标签

`精选清单` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # Awesome AI Gateway Awesome
> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 240+ gateways, 
> L61: > **Why this matters:** the same task can cost **100× more** depending on the model behind your gateway. An **AI ga

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 17 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 134 --> 166
    line [141, 143, 145, 136, 148, 154, 156, 157, 158, 157, 158, 160, 161, 162, 163, 164, 164]
```

2026-10-31 141 → 2026-12-03 164（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `38ac17a12b05` · [字段定义](../../DATASET.md)*
