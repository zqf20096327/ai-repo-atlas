# Myriad-You/Myriad

⭐ 145 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Myriad-You/Myriad) · [官网](https://myriad.you) · 个人维护 · 中文 README

**自托管个人主页与创作工作室：聚合平台数据并内置站级 AI 人格**

以 Rust + React 构建的单租户自托管站点，聚合 GitHub、Steam、Bilibili、网易云等 11 个平台数据到 PostgreSQL，供报告卡、媒体库与平台报告共用。站点可配置一个统一人格角色：带 2.5D 面部（浏览器内分层网格变形，服务端无 GPU 推理）、逐字回复与口型同步；Agent 分 Chat 与 Work 模式，支持记忆、技能、定时任务与 MCP。另含 Tapp 沙盒小应用、Hugo 静态博客、ActivityPub 联邦、QQ/Telegram/Discord/飞书群组接入。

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

- 11 平台数据聚合入库，报告卡/媒体库/报告共用同一数据库
- 2.5D 面部在浏览器播放，服务端无 GPU 推理；转向由图像编辑模型预生成
- Agent 分 Chat/Work 两模式，支持 MCP、技能与定时任务
- Tapp 小应用运行于带权限审批的沙盒，附 Playground、Store 与 CLI

## 适用场景

- 把各平台动态聚合到一个自托管个人主页
- 给站点配置一个可对话、可执行操作的 AI 人格
- 自托管博客与订阅阅读（RSS/Notion/RSSHub）
- 用一句话生成并安装站点小应用（Tapp）

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L32: **Myriad is a self-hosted personal homepage.** It gathers what you leave on other platforms into one site, and give
> L46: - **Chat and Help**: a long press on empty space opens the panel, and Tab switches between the two modes. In Chat s
> L142: May propose handing a noticed item to Work; accepting is not autonomy. Optional TTS, listening, and long-press liv

## 星数曲线

```mermaid
xychart-beta
    title "Myriad-You/Myriad 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 126 --> 146
    line [127, 129, 130, 133, 134, 135, 136, 137, 138, 141, 143, 144, 145, 145]
```

2026-11-29 127 → 2026-12-28 145（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5dac76e317ef` · [字段定义](../../DATASET.md)*
