# anbeime/ai-trend-publish

⭐ 26 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/anbeime/ai-trend-publish) · [官网](https://ai-trend-publish.vercel.app) · 个人维护 · 中文 README

**面向内容创作者的热点采集与 AI 内容自动生成发布平台**

由微信小程序、FastAPI 后端与 React 前端组成的内容创作平台，由四个仓库合并重构而成。热点采集覆盖 Miyucaicai AI 热榜、V2EX、微博、知乎四个数据源；内容生成提供 LLM 文案、TTS 语音（支持情感控制与音色克隆）、AI 图片与数字人视频，内部为 7 步 Agent 流水线（热点→脚本→分镜→合成→质检→适配→发布）；发布通道支持微信公众号与小红书，抖音/B站/Twitter 开发中；内嵌 cobalt 媒体下载引擎，提供 CLI 工具链与 Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 步 Agent 流水线：热点→脚本→分镜→合成→质检→适配→发布
- 文案/语音/图片/数字人视频四类 AI 内容生成，语音支持情感控制与音色克隆
- 微信公众号草稿箱 API 与小红书 Cookie 认证双发布通道
- 内嵌 cobalt 媒体下载引擎，覆盖 YouTube、Bilibili、TikTok 等 9 个平台

## 适用场景

- 从各平台热榜采集热点并自动生成公众号文章
- 用数字人视频工作流批量产出短视频内容
- 将生成的图文一键发布到公众号和小红书
- 下载多平台素材用于二次创作

## 场景标签

`工作流自动化` `AI 写作` `语音合成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L16: 一个集微信小程序 + FastAPI 后端 + React 前端的 **AI 内容创作全栈平台**，支持热点采集、AI 内容生成（文章/视频/数字人）、多平台自动发布。
> L39: ### AI 内容生成
> L44: - **工作流引擎** — 7 步 Agent 流水线（热点→脚本→分镜→合成→质检→适配→发布）

## 星数曲线

```mermaid
xychart-beta
    title "anbeime/ai-trend-publish 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-18", "2026-12-26"]
    y-axis "stars" 25 --> 28
    line [26, 27, 26, 26]
```

2026-11-27 26 → 2026-12-26 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c33f1b6d603b` · [字段定义](../../DATASET.md)*
