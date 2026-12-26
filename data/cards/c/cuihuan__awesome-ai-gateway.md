# cuihuan/awesome-ai-gateway

⭐ 173 · Python · CC0-1.0 · 推送 2026-12-25 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**面向工程师的 AI Gateway 选型清单：280+ 网关决策树与手册**

一份中立的 AI Gateway 策展清单与九章节手册：按路由、成本、可观测性、合规、缓存、K8s、MCP/Agent 等需求组织 280+ 个网关的决策树，提供五轴评分、可复现成本基准（单元测试脚本计算、CI 每日刷新 stars）、延迟实测数据，并披露 CVE、归档项目与排除项。双语（英文/简体中文），CC0 许可，声明无厂商赞助与联盟链接。附手册讲解网关工作机制、故障模式、缓存经济学与自审计方法。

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

- 280+ 网关的决策树，按需求快速匹配（路由/成本/合规/K8s/MCP）
- 可复现成本基准：单元测试脚本计算、附日期证据
- 独立实测网关延迟（如 Bifrost 0.57 ms、LiteLLM 6.62 ms）
- 9 章手册讲解网关原理与故障模式，全部上线

## 适用场景

- 为项目挑选自托管或托管 AI 网关
- 评估通过网关路由 Claude Code/Codex 的兼容性
- 核算不同模型下 100K-token 报告的成本差异
- 按手册对现有网关做自审计

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L26:  Decision tree: which AI gateway should you use? Hosted (OpenRouter, Vercel, Cloudflare, Bedrock, Azure, Vertex, Po
> L101: _The list tells you **which** gateway; these chapters teach you **how they work and why they fail** — same evidenc

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-26"]
    y-axis "stars" 160 --> 174
    line [161, 162, 163, 164, 165, 168, 169, 170, 171, 172, 173]
```

2026-11-27 161 → 2026-12-26 173（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `b5fa192ecda3` · [字段定义](../../DATASET.md)*
