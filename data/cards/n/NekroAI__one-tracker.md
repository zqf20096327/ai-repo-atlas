# NekroAI/one-tracker

⭐ 55 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/NekroAI/one-tracker) · [官网](https://ot.nekro.ai/) · 组织维护 · 中文 README

**为 AI 开发者比较多家模型中转站实时价格的追踪平台**

部署在 Cloudflare 上的开源大模型价格比较平台，面向 AI 开发者和企业用户。用户配置多个 OneHub/NewAPI/OneAPI 中转站地址后，平台通过对应解析器拉取价格数据，基于充值比例、模型倍率、分组倍率统一计算真实 Token 成本，为每个模型自动选择最优供应商并持久化，另提供多维度筛选、排序、供应商概览统计与匿名显示。提供在线比价页面（ot.nekro.ai/pricing），无需注册即可使用完整比价功能；支持自行部署、修改和扩展。许可证为 MITNC-1.0（MIT + NO CLAUDE）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OneHub、NewAPI、OneAPI 三类中转站格式解析，含分组定价、Token 定价、按次定价
- 基于充值比例与模型倍率的 Token 成本标准化计算
- 为每个模型自动选择最优供应商，支持手动调整与批量操作并持久化
- 基于 Cloudflare Workers/Pages/D1 的无服务器部署

## 适用场景

- 同时比较我使用的多个中转站的价格，选出最优惠的模型供应商
- 统一换算不同站点的充值比例和倍率，得到真实 Token 成本
- 按模型筛选排序，批量管理各供应商的选择配置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: **One Tracker** 是一个部署在 Cloudflare 上的开源大模型价格比较平台。它专为AI开发者和企业用户设计，通过统一的解析引擎，让您可以实时比较**多个大模型供应商的价格**，包括 OneAPI、NewAPI、O
> L13: - **🔍 多源站价格聚合**: 支持 OneHub、NewAPI、OneAPI 等多种中转站格式，自动解析不同API的价格数据
> L15: - **⚡ 智能供应商选择**: 为每个模型自动选择最优供应商，支持手动调整和批量操作，选择持久化存储

## 星数曲线

```mermaid
xychart-beta
    title "NekroAI/one-tracker 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2026-12-21 55 → 2026-12-22 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `33cc06d18c22` · [字段定义](../../DATASET.md)*
