# anbeime/ai-trend-publish

⭐ 26 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/anbeime/ai-trend-publish) · [官网](https://ai-trend-publish.vercel.app) · 个人维护 · 中文 README

**内容创作者的 AI 热点采集与多平台自动发布全栈平台**

由微信小程序、FastAPI 后端与 React 前端组成的全栈平台，从四个热点数据源（Miyucaicai 热榜、V2EX、微博、知乎）采集热点，经 7 步 Agent 流水线生成文案、语音、图片与数字人视频，并发布到微信公众号与小红书（Cookie 认证），抖音/B站/Twitter 通道标注为开发中；内嵌 cobalt 引擎下载多平台媒体。后端用 Celery+Redis 处理异步任务，数据存 PostgreSQL 15，支持 Docker Compose 一键部署，另提供 CLI 工具链。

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

- 7 步 Agent 流水线（热点→脚本→分镜→合成→质检→适配→发布）
- LLM 文案 + TTS 语音（音色克隆）+ AI 图片 + 数字人视频生成
- 微信公众号草稿箱 API 与小红书 Cookie 认证发布
- 内嵌 cobalt 引擎，支持 YouTube/Bilibili/TikTok 等平台媒体下载

## 适用场景

- 每天自动从多个热榜采集热点并生成公众号文章
- 批量制作数字人短视频并发布到小红书
- 下载各平台素材作为二次创作原料

## 场景标签

`AI 写作` `语音合成` `视频生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L39: ### AI 内容生成
> L44: - **工作流引擎** — 7 步 Agent 流水线（热点→脚本→分镜→合成→质检→适配→发布）
> L16: 一个集微信小程序 + FastAPI 后端 + React 前端的 **AI 内容创作全栈平台**，支持热点采集、AI 内容生成（文章/视频/数字人）、多平台自动发布。

## 星数曲线

```mermaid
xychart-beta
    title "anbeime/ai-trend-publish 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 25 --> 28
    line [26, 27, 26, 26]
```

2026-11-24 26 → 2026-12-23 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `28390d17e333` · [字段定义](../../DATASET.md)*
