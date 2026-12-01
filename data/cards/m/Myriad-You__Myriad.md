# Myriad-You/Myriad

⭐ 129 · Rust · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/Myriad-You/Myriad) · [官网](https://myriad.you) · 个人维护 · 中文 README

**自托管个人主页：聚合平台数据并配备可对话的 2.5D 站点人设**

单租户自托管站点，用 Rust（后端）+ React 19/Astro（前端）+ PostgreSQL 构建。核心模块：主页网格布局与 11 个平台（GitHub、Steam、Bilibili、网易云、Bangumi 等）数据聚合与报告卡；站点级 persona 通过 Agent 面板与访客对话，Work 模式支持计划、确认、执行（含 memory、skills、定时任务、MCP），并可接入 QQ/Telegram/Discord/飞书群聊与私聊；2.5D 立绘在浏览器端基于图层播放，无 GPU 推理；另有无限画布图书馆、Tapp 小应用沙箱与 CLI、Hugo 静态博客、ActivityPub/MFP 联邦。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个平台数据聚合到统一 PostgreSQL，供报告卡/图书馆/报告读取
- 站点级 persona：Chat 与 Help/Work 双模式，支持 MCP、定时任务与群聊 Bot
- 浏览器端 2.5D 立绘驱动（Anime2.5DRig），服务器无 GPU 推理
- Tapp 小应用沙箱与 Playground（一句话描述生成应用预览）

## 适用场景

- 把散落在各平台的数据聚合到一个自托管主页
- 给个人站点配置一个可对话、可代办事的人格角色
- 自托管博客与订阅阅读器（RSS/Notion/RSSHub）
- 通过 ActivityPub 与其他站点联邦互通

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L32: **Myriad is a self-hosted personal homepage.** It gathers what you leave on other platforms into one site, and give
> L46: - **Chat and Help**: a long press on empty space opens the panel, and Tab switches between the two modes. In Chat s
> L104: - Write notes in the studio; published notes become a static blog built with a Hugo theme at `/blog`. The pages ru

## 星数曲线

```mermaid
xychart-beta
    title "Myriad-You/Myriad 星数(近 18 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-01"]
    y-axis "stars" 89 --> 132
    line [103, 105, 108, 110, 92, 113, 114, 116, 117, 119, 121, 120, 122, 123, 124, 127, 129, 129]
```

2026-10-29 103 → 2026-12-01 129（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `38cdfd27dee4` · [字段定义](../../DATASET.md)*
