# cuihuan/awesome-ai-gateway

⭐ 172 · Python · CC0-1.0 · 推送 2026-12-22 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**AI 网关选型清单：280+ 网关决策树+9章手册+可复现基准**

以清单形式收录 280+ 个 AI 网关（托管与自托管开源），提供按路由、成本、可观测性、合规、缓存、K8s、MCP 等需求组织的决策树，并附 9 章手册讲解网关工作原理与故障模式。成本数据由带单元测试的脚本从公开定价计算，stars 经 CI 每日刷新，每项声明附带日期化证据；标注 CVE 与归档项目、排除灰色中转，声明无厂商赞助与联盟链接。提供中英双语版本与在线站点。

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

- 280+ 网关的决策树，按路由/成本/合规/缓存/K8s/MCP 等需求分支
- 9 章手册覆盖兼容性、路由、可观测性、故障转移、缓存经济学、计费、审计
- 成本表由单元测试脚本从公开定价数据计算，附延迟实测数据
- 中英双语，CC0 许可，声明无厂商赞助与联盟链接

## 适用场景

- 为团队选择自托管或托管 AI 网关
- 评估网关自身带来的延迟与协议兼容风险
- 了解网关缓存、计费、重试机制的实际行为

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L26:  Decision tree: which AI gateway should you use? Hosted (OpenRouter, Vercel, Cloudflare, Bedrock, Azure, Vertex, Po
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `72ff69d6d38b` · [字段定义](../../DATASET.md)*
