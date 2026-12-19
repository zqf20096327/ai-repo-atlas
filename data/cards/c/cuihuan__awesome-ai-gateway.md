# cuihuan/awesome-ai-gateway

⭐ 171 · Python · CC0-1.0 · 推送 2026-12-18 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**280+ AI 网关的选型决策清单与工作机制手册**

以 awesome-list 形式组织的 AI 网关（API 网关/路由层）选型资料：提供按路由、成本、可观测性、合规、缓存、K8s、MCP/agent 等需求分支的决策树，覆盖 280+ 托管与自托管网关项目；配套 9 章手册讲解网关兼容面、路由、缓存经济学、计量等机制；成本数据由单元测试脚本从公开定价计算，stars 经 CI 每日刷新，并披露 CVE 与归档项目。CC0 许可，中英双语。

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

- 按需求分支的 280+ 网关决策树与五轴评分
- 9 章手册讲解网关工作原理与故障模式
- 成本数据由单元测试脚本从公开定价计算，stars 经 CI 刷新
- 披露 CVE、归档/停滞项目，中英双语

## 适用场景

- 为多模型接入挑选合适的 AI 网关
- 评估自托管与托管网关的成本与延迟开销
- 了解网关缓存、计量、故障转移的内部机制

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L20:  How this list works, in four steps: pick by requirement (routing, cost, observability, compliance, supply-chain, c
> L59: > **Why this matters:** the same task can cost **up to ~55× more** depending on the model behind your gateway (2026

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-19"]
    y-axis "stars" 156 --> 172
    line [158, 157, 158, 160, 161, 162, 163, 164, 165, 168, 169, 170, 171, 171]
```

2026-11-20 158 → 2026-12-19 171（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `2840b870f1c7` · [字段定义](../../DATASET.md)*
