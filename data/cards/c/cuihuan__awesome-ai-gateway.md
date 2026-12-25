# cuihuan/awesome-ai-gateway

⭐ 172 · Python · CC0-1.0 · 推送 2026-12-24 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**开发者的 AI 网关选型清单：280+ 网关决策树与基准**

面向需要为应用选择 AI 网关（LLM API 聚合/路由层）的工程师的策展清单：提供 280+ 网关的决策树、九章节工作原理手册（协议兼容、路由、可观测性、缓存经济学、计费计量等）、可复现的成本基准脚本与带日期的证据链。条目按需求维度（成本、合规、K8s、MCP/agents、缓存等）组织，含托管与自托管开源项目，提供英文与简体中文双语版本，采用 CC0 许可，声明无厂商赞助与联盟链接，通过 CI 每日刷新 stars 数据。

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

- 280+ 网关的按需求决策树与五轴评分
- 九章节网关工作原理手册（缓存、故障转移、计量等）
- 成本基准由单元测试脚本计算，结果可复现
- 英文与简体中文双语内容

## 适用场景

- 为我的项目挑选合适的 AI 网关（托管 vs 自托管）
- 了解网关如何影响成本、延迟与提示隐私
- 用自测方法审计我正在用的网关

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L26:  Decision tree: which AI gateway should you use? Hosted (OpenRouter, Vercel, Cloudflare, Bedrock, Azure, Vertex, Po
> L59: > **Why this matters:** the same task can cost **up to ~55× more** depending on the model behind your gateway (2026

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-25"]
    y-axis "stars" 159 --> 173
    line [160, 161, 162, 163, 164, 165, 168, 169, 170, 171, 172, 172]
```

2026-11-26 160 → 2026-12-25 172（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `552383d8ac20` · [字段定义](../../DATASET.md)*
