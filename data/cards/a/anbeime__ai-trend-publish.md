# anbeime/ai-trend-publish

⭐ 26 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/anbeime/ai-trend-publish) · [官网](https://ai-trend-publish.vercel.app) · 个人维护 · 中文 README

**给内容创作者的热点采集与 AI 文章/视频生成发布平台**

由微信小程序、FastAPI 后端与 React 前端构成的全栈内容平台，由四个项目合并重构而成。功能覆盖四个热点数据源采集（Miyucaicai/V2EX/微博/知乎）、AI 内容生成（LLM 文案、TTS 语音、AI 图片、数字人视频，含 7 步 Agent 流水线）、微信公众号与小红书自动发布（抖音/B站/Twitter 标注为开发中），并内嵌 cobalt 媒体下载引擎支持 21+ 平台。提供 pip/npm 源码启动与 Docker Compose 一键部署两条路径；PostgreSQL 与 Redis 标注为可选。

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
- 数字人视频生成支持 WaveSpeed InfiniteTalk、火山引擎 Ark Seedance、Agnes Video
- 内嵌 cobalt 引擎下载 YouTube/Bilibili/TikTok 等 21+ 平台媒体
- Docker Compose 一键部署与微信小程序端

## 适用场景

- 每天自动抓取 AI/技术热点并生成公众号文章
- 批量生成带 TTS 语音的短视频并发布到小红书
- 从 YouTube 等平台下载素材用于内容二次创作

## 场景标签

`AI 写作` `语音合成` `视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L16: 一个集微信小程序 + FastAPI 后端 + React 前端的 **AI 内容创作全栈平台**，支持热点采集、AI 内容生成（文章/视频/数字人）、多平台自动发布。
> L44: - **工作流引擎** — 7 步 Agent 流水线（热点→脚本→分镜→合成→质检→适配→发布）
> L39: ### AI 内容生成

## 星数曲线

```mermaid
xychart-beta
    title "anbeime/ai-trend-publish 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 25 --> 28
    line [26, 27, 26, 26]
```

2026-11-20 26 → 2026-12-19 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `da4aa56ff4e8` · [字段定义](../../DATASET.md)*
