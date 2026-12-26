# kirillgreen/radaric-pro

⭐ 14 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/kirillgreen/radaric-pro) · [官网](https://radaric.pro) · 个人维护

**面向内容策展人的 AI 筛选器：按你的编辑标准过滤并聚合多源内容**

自托管的内容策展平台：从 RSS（含 OPML 批量导入）、YouTube（转写评估）、Telegram、Twitter/X、Parallel 网络监控等数百个来源采集条目，用 AI 按用户自定义编辑标准过滤，每次决策展示推理理由；将跨来源报道同一事件的帖子聚合成故事，并从策展人反馈中持续学习（反馈知识库、重筛机制）。提供 Feedly 风格工作台、多账号数据隔离与角色管理、Notion 导出。需 Node.js 22+/PostgreSQL 16+，支持 Docker Compose 部署；解析 feed 前必须先配置 AI key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 全局 prompt + 每来源 prompt 的 AI 过滤，决策附推理说明
- 基于反馈知识库的学习与 run AI rules 重筛
- 跨来源同事件故事聚合（后台 worker）
- 多用户数据隔离、ADMIN/USER 角色、可选 Stripe 计费（自托管模式可绕过）

## 适用场景

- 个人或团队用自有编辑标准筛掉低相关度的订阅内容
- 把多个来源对同一事件的报道聚合成一条故事线索
- 用 tracked question 维护带引用的持续更新的主题答案
- 公司内部自托管部署内容监控工作台

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: An intelligent assistant for content curators. Radaric collects items from
> L4: hundreds of sources, filters them against your own editorial criteria with AI,
> L37: |AI|OpenRouter and Anthropic Claude via the Vercel AI SDK; OpenAI embeddings|

## 星数曲线

```mermaid
xychart-beta
    title "kirillgreen/radaric-pro 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-12", "2026-12-19", "2026-12-26"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-11-29 11 → 2026-12-26 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `11b1961fa399` · [字段定义](../../DATASET.md)*
