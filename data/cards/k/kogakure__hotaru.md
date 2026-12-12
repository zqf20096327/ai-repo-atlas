# kogakure/hotaru

⭐ 4 · TypeScript · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/kogakure/hotaru) · [官网](https://hotaru.rocks) · 个人维护

**自托管 RSS 阅读器：按 Signal/Facts/Hype 打分排序信息流**

自托管的 feed 阅读器，聚合 RSS/Atom、YouTube 频道、GitHub releases、无 feed 网页与 JSON API 等来源，对每条条目生成摘要与 Signal/Facts/Hype 三项评分，并按用户关键词、来源权重与新鲜度排序。用户投票与标签驱动每日口味复审调整权重；每条 AI 调用记录成本并受月度预算约束。单 Docker 容器 + SQLite 运行，无托管版，AI 功能需自备 OpenRouter key，未配置 key 时仍可作为普通阅读器使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每条条目输出 Signal/Facts/Hype 三项评分与摘要
- For you 排序展示每张卡片的排名理由，权重调整可撤销
- AI 调用逐条记录成本，按用户设月度硬预算
- 多客户端：PWA、CLI、TUI、MCP server、浏览器扩展

## 适用场景

- 把多个来源的信息流聚合并过滤掉营销噪音
- 自托管管理自己的订阅源与阅读偏好
- 给本地 agent 通过 MCP 接入自己的阅读器数据

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A self-hosted feed reader that sorts the signal from the noise.
> L68: - Optional: an OpenRouter key for the AI features. Without one, Hotaru is a plain feed reader. Each user can bring 

## 星数曲线

```mermaid
xychart-beta
    title "kogakure/hotaru 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-07 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f08f65ab052c` · [字段定义](../../DATASET.md)*
