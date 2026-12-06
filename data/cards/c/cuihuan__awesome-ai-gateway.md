# cuihuan/awesome-ai-gateway

⭐ 164 · Python · CC0-1.0 · 推送 2026-12-05 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**AI 网关选型清单：280+ 网关决策树、9 章手册与可复现成本基准**

面向需要在众多 AI 网关中做选择的工程师：提供覆盖 280+ 网关的决策树、五轴评分与基于公开定价数据的可复现成本基准脚本（stars 每日经 CI 刷新），并附 9 章手册讲解网关的路由、缓存、计费、故障转移等机制与失效模式，另附测试/审计自测方法。清单以 CC0 发布，声明不接受厂商赞助，中英双语，标注归档/停更项目并披露 CVE。清单本身不运行服务，供查阅与验证。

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

- 280+ 网关的决策树与按需求快速选型表
- 由单元测试脚本计算的模型成本对比表与延迟实测数据
- 9 章手册讲解网关工作原理与失效模式，附自测/自审计方法
- CC0 许可、无厂商赞助、中英双语

## 适用场景

- 为团队挑一个自托管或托管 AI 网关
- 评估接入网关后延迟、成本与缓存折扣的影响
- 给自己的网关做协议兼容性与计费自审计

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L59: > **Why this matters:** the same task can cost **up to ~55× more** depending on the model behind your gateway (2026
> L101: _The list tells you **which** gateway; these chapters teach you **how they work and why they fail** — same evidenc

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 14 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06"]
    y-axis "stars" 134 --> 166
    line [136, 148, 154, 156, 157, 158, 157, 158, 160, 161, 162, 163, 164, 164]
```

2026-11-06 136 → 2026-12-06 164（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `15ef7745433a` · [字段定义](../../DATASET.md)*
