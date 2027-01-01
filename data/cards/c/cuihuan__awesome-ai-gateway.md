# cuihuan/awesome-ai-gateway

⭐ 174 · Python · CC0-1.0 · 推送 2026-12-31 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**AI/LLM 网关选型决策清单：决策树+成本基准+手册**

以清单/手册/基准三部分组织的 AI 网关决策指南：收录 325+ 网关，按需求（路由、成本、可观测性、合规、缓存、K8s、MCP）组织决策树；以单元测试脚本从公开定价数据计算模型成本表，提供延迟测量、数据保留与 SSO 矩阵、MCP 网关跟踪；另附九章手册讲解网关工作与失效机制。声明 CC0 许可、无厂商赞助与推广链接，提供英文/简体中文双语及机器可读 API。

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

- 325+ 网关的决策树，按路由/成本/合规等需求分支推荐
- 可复现成本基准：单元测试脚本从公开定价数据计算
- 数据保留与 SSO-tax 矩阵、MCP 网关跟踪
- 九章手册讲解网关协议兼容、路由、缓存经济学等机制

## 适用场景

- 为团队挑选自托管或托管 AI 网关时做需求对照
- 评估同一任务经由不同网关/模型的成本差异
- 排查 Claude Code 等编码 agent 经网关转发失效的问题

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 325+ gateways, 
> L59: > **Why this matters:** the same task can cost **up to ~55× more** depending on the model behind your gateway (2026
> L101: _The list tells you **which** gateway; these chapters teach you **how they work and why they fail** — same evidenc

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-26", "2027-01-01"]
    y-axis "stars" 163 --> 175
    line [164, 165, 168, 169, 170, 171, 172, 173, 174]
```

2026-12-03 164 → 2027-01-01 174（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `da6cf53854f2` · [字段定义](../../DATASET.md)*
