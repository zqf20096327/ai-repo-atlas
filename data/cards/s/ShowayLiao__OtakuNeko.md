# ShowayLiao/OtakuNeko

⭐ 30 · Python · 推送 2026-12-22 · [GitHub](https://github.com/ShowayLiao/OtakuNeko) · 个人维护 · 中文 README

**二次元爱好者的 LLM 番剧管理与聊天助手**

个人番剧管理与分析应用：同步 Bangumi 收藏，提供 LangGraph ReAct Agent 驱动的多轮聊天（7 个内置工具、Tool Calling 可视化、多模型与角色人格切换）、AI 画像与年度报告海报生成、可视化排班表、qBittorrent+RSS 追番下载集成。前后端分离（FastAPI + Next.js），支持 SQLite 本地模式与 PostgreSQL+Redis Docker 云模式双部署。当前处于 Beta 早期，迭代频繁；Docker 镜像可用性不保证，README 建议优先本地开发模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LangGraph ReAct Agent 含 7 个工具（查条目、搜声优、看评价、生成画像等）
- Bangumi + 豆瓣双平台收藏同步与智能筛选
- AI 画像：成分鉴定雷达图、四象限分析、年度报告海报
- 双模式部署：SQLite 零依赖本地 / PostgreSQL+Redis Docker Compose

## 适用场景

- 同步并管理我在 Bangumi 的全部追番收藏
- 和 AI 助手聊番剧、查制作人员、要个性化推荐
- 生成我的二次元成分画像和年度看番报告
- 用拖拽排班表安排追番计划并导出到日历

## 场景标签

`AI 助手` `推荐系统` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L32:  OtakuNeko 不仅仅是一个个人助手，它是你的赛博看番搭子 🐱
> L33:  它能同步 Bangumi (bgm.tv) 收藏，通过 AI 深度分析你的二次元成分，
> L89: - **📚 收藏管理系统** — 网格/列表双视图，Bangumi + 豆瓣双平台同步，智能搜索筛选

## 星数曲线

```mermaid
xychart-beta
    title "ShowayLiao/OtakuNeko 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 29 --> 32
    line [31, 30, 30]
```

2026-11-24 31 → 2026-12-23 30（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bf570207e5ee` · [字段定义](../../DATASET.md)*
