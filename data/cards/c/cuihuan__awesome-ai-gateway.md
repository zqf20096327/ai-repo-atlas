# cuihuan/awesome-ai-gateway

⭐ 173 · Python · CC0-1.0 · 推送 2026-12-27 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**面向开发者的 AI 网关选型清单与九章工作原理手册**

收录 280+ 个 AI 网关的决策树与双语清单，按路由、成本、可观测性、合规、缓存、K8s、MCP/agent 等需求组织，提供五轴评分、可复现成本基准与逐条标注日期的证据。配套九个章节的手册讲解网关的兼容层、路由、可观测性、缓存经济学、虚拟密钥计费、MCP 流量与审计测试方法。声明 CC0 许可、无厂商赞助与返利链接，-stars 与成本表通过 CI 每日刷新。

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

- 280+ 网关的决策树与按需求索引的快速答案表
- 可复现成本基准：同一 100K-token 报告各模型花费对比脚本
- 独立测量的网关自身延迟数据与协议保真度测试
- 九章节手册覆盖兼容层、路由、缓存、计费、MCP 与审计

## 适用场景

- 为项目挑选自托管或托管 AI 网关时按成本/合规/路由需求筛选
- 评估网关引入的延迟、缓存失效与提示词可见性风险
- 按手册章节学习网关的失败模式并做自审计

## 场景标签

`精选清单` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L26:  Decision tree: which AI gateway should you use? Hosted (OpenRouter, Vercel, Cloudflare, Bedrock, Azure, Vertex, Po
> L101: _The list tells you **which** gateway; these chapters teach you **how they work and why they fail** — same evidenc

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 160 --> 174
    line [161, 162, 163, 164, 165, 168, 169, 170, 171, 172, 173, 173]
```

2026-11-28 161 → 2026-12-27 173（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `07787d04f272` · [字段定义](../../DATASET.md)*
