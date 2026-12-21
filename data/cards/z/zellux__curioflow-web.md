# zellux/curioflow-web

⭐ 12 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/zellux/curioflow-web) · [官网](https://curioflow.net) · 个人维护

**自托管阅读库：RSS/简报/网页/PDF/播客聚合与 AI 摘要**

自托管的多平台阅读与知识库应用：将 RSS/Atom 订阅、新闻简报、保存的网页和 PDF 汇入个人服务器上的统一书库，提供无干扰阅读、AI 摘要、按需翻译、四种颜色高亮与边注、全库搜索，并支持 iOS/iPadOS、Kindle、Chrome 客户端与移动同步协议。Web 后端为 Next.js/TypeScript，本地用 SQLite，生产用 PostgreSQL，通过 Docker Compose 部署。AI 功能依赖用户自行提供的 LLM API 凭据。iOS 客户端闭源，经 App Store 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RSS/简报/网页/PDF 统一聚合到自托管书库
- AI 摘要与按需翻译，基于用户自备 LLM 凭据
- 四色高亮、边注与全库搜索跨端同步
- 提供 iOS、Kindle、Chrome 扩展等多端客户端与开放移动同步协议

## 适用场景

- 在一台自己的服务器上聚合管理各类订阅与稍后读内容
- 在 iPhone/iPad/Kindle 多设备离线阅读并同步进度与笔记
- 对保存的文章生成要点摘要并按需翻译
- 通过私有简报地址订阅 newsletter

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: Curioflow is a self-hosted, multi-platform reading, source-flow, and knowledge-library application. Gather RSS & Ato
> L45: > **Repository scope:** This repository contains the open-source web/backend server, the Chrome extension, and the 
> L95: Curioflow uses user-provided LLM credentials. Resource and monthly managed-work limits are configurable through env

## 星数曲线

```mermaid
xychart-beta
    title "zellux/curioflow-web 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-12", "2026-12-21"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-06 10 → 2026-12-21 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6d171c38e971` · [字段定义](../../DATASET.md)*
