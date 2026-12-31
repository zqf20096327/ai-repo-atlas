# Hassaan146/ai-client-finder

⭐ 18 · Python · 推送 2026-12-29 · [GitHub](https://github.com/Hassaan146/ai-client-finder) · [官网](https://ai-client-finder.vercel.app) · 个人维护

**面向自由职业者的 AI 找客户线索 Agent，搜索并起草触达消息**

一个与行业无关的 AI Agent 应用：从 18 个来源搜索潜在客户，诊断其业务问题、按百分比影响映射解决方案并起草首次触达消息，以闪卡形式交付，面向个人自由职业者与代理机构。技术栈为 Python 与 FastAPI，通过 .env 配置来源与 LLM 多 key 池（逗号分隔，可各填 2–3 个 key 避免中断），提供 validate_keys.py 脚本校验 key 与配额，来源按 A–H 八个层级组织，部分来源无需 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 搜索 18 个来源并按 A–H 八个层级组织线索
- 诊断客户问题、按百分比影响映射解决方案并起草触达消息
- LLM key 逗号分隔多 key 池，配额校验脚本与空 key 跳过
- 部分来源（DuckDuckGo、HN、Overpass、WHOIS 等）无需 key

## 适用场景

- 为我的自由职业服务自动寻找潜在客户并起草首封触达消息
- 按搜索/招聘/地图/社交/政府招标等层级批量收集线索
- 多 key 池配置下稳定跑批量线索发现任务

## 场景标签

`网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L7: Niche-agnostic AI agent that **finds a business → diagnoses its problems → maps solutions with %-impact → drafts the
> L1: Client Finder searches 18 sources and drafts the first message

## 星数曲线

```mermaid
xychart-beta
    title "Hassaan146/ai-client-finder 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-30 18 → 2026-12-31 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d030876f4639` · [字段定义](../../DATASET.md)*
