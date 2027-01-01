# anbeime/ai-trend-publish

⭐ 28 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/anbeime/ai-trend-publish) · [官网](https://ai-trend-publish.vercel.app) · 个人维护 · 中文 README

**面向内容创作者的 AI 热点采集、内容生成与多平台自动发布平台**

由微信小程序、FastAPI 后端与 React 前端组成的全栈平台：从 Miyucaicai AI 热榜、V2EX、微博、知乎等数据源采集热点，经 7 步 Agent 流水线（热点→脚本→分镜→合成→质检→适配→发布）生成文章、TTS 语音、AI 图片与数字人视频，再发布到微信公众号草稿箱与小红书（抖音/B站/Twitter 标注为开发中）。内嵌 cobalt 引擎支持 21+ 平台媒体下载。部署方式包括 pip+uvicorn 源码启动与 Docker Compose；PostgreSQL 与 Redis 标注为可选。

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

- 7 步 Agent 工作流引擎覆盖热点采集到发布全流程
- LLM 文案、TTS 语音、AI 图片、数字人视频四类内容生成
- 微信公众号与小红书自动发布，多平台媒体下载
- 微信小程序 + FastAPI + React 三端架构

## 适用场景

- 把 AI 领域热点自动整理成文章并发布到公众号
- 批量生成带语音或数字人的短视频内容
- 从多个平台下载素材用于二次创作
- 为站群项目定时产出日报/周报内容

## 场景标签

`工作流自动化` `AI 写作` `语音合成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L16: 一个集微信小程序 + FastAPI 后端 + React 前端的 **AI 内容创作全栈平台**，支持热点采集、AI 内容生成（文章/视频/数字人）、多平台自动发布。
> L44: - **工作流引擎** — 7 步 Agent 流水线（热点→脚本→分镜→合成→质检→适配→发布）
> L112: |AI 集成|GLM-4、Agnes AI、SiliconFlow、WaveSpeed、Ark Seedance|

## 星数曲线

```mermaid
xychart-beta
    title "anbeime/ai-trend-publish 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-18", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 29
    line [26, 27, 26, 27, 28, 28]
```

2026-12-02 26 → 2027-01-01 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `430bc577150b` · [字段定义](../../DATASET.md)*
