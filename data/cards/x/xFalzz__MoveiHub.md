# xFalzz/MoveiHub

⭐ 27 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/xFalzz/MoveiHub) · [官网](https://moveihub.vercel.app) · 个人维护

**面向影迷的双语电影流媒体平台：合法片源放映与推荐**

基于 Next.js 15 + Prisma + PostgreSQL 的双语（英语/印尼语）电影电视平台，整合 TMDB 与 JustWatch 目录数据、地区化合法流媒体检索、65 部公有领域/CC 许可影片的无广告放映室、对比工作台、片单管理（Taste DNA 与 JSON 导出）、创作者提交门户与零信任管理后台。AI 部分：基于 Vercel AI SDK 的 MoveiBot 影院顾问（6 个目录工具调用、防剧透模式、多模型流式故障转移）与 5 层推荐引擎。支持 PWA 安装与离线回退。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 90 部经验证合法影片的放映室（公有领域/CC0/CC BY/CC BY-NC-SA 来源）
- MoveiBot 影院顾问：6 个实时目录工具、防剧透模式、提示注入防护
- 5 层推荐引擎（Taste DNA 匹配、双片连映、情绪预设等）
- Bunny Stream HLS 路径级令牌签名与 HMAC 播放授权

## 适用场景

- 观看无广告的公版与开放许可经典影片
- 对比任意两部影视的评分、票房 ROI 与类型重叠
- 让 AI 顾问按目录推荐并直接在聊天中播放影片
-  filmmakers 通过创作者门户提交作品并分成

## 场景标签

`推荐系统` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: **MoveiHub** is a production-grade, bilingual (**English & Bahasa Indonesia**) global cinema platform built on an e
> L106: |**AI Concierge SDK**|Vercel AI SDK `7` (`ai`, `@ai-sdk/react`, `@ai-sdk/google`, `@ai-sdk/openai`)|
> L35: ### MoveiBot Cinema Concierge (`/ai`)

## 星数曲线

```mermaid
xychart-beta
    title "xFalzz/MoveiHub 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-30", "2026-12-31"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-21 26 → 2026-12-31 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0a70a1c5d450` · [字段定义](../../DATASET.md)*
