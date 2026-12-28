# anbeime/ai-trend-publish

⭐ 27 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/anbeime/ai-trend-publish) · [官网](https://ai-trend-publish.vercel.app) · 个人维护 · 中文 README

**面向内容创作者的 AI 热点采集与文章/视频自动发布平台**

由微信小程序、FastAPI 后端与 React 前端组成的 AI 内容创作平台：从 Miyucaicai 热榜、V2EX、微博、知乎采集热点，经 7 步 Agent 流水线（热点→脚本→分镜→合成→质检→适配→发布）生成文案、TTS 语音、图片与数字人视频，再发布到微信公众号（草稿箱 API）与小红书（Cookie 认证）；抖音/B站/Twitter 通道标注为开发中。内嵌 cobalt 媒体下载引擎支持 21+ 平台素材获取，提供 Docker Compose 一键部署与 CLI 工具链，由四个既有项目合并重构而成。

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
- 数字人视频生成（WaveSpeed InfiniteTalk、Ark Seedance）与情感控制/音色克隆 TTS
- 内嵌 cobalt 引擎下载 YouTube/Bilibili/TikTok 等 21+ 平台媒体
- 微信公众号草稿箱 API 与小红书 Cookie 认证自动发布

## 适用场景

- 从多平台热点自动生成图文并定时发公众号
- 批量制作数字人短视频发布到多个社媒平台
- 采集各大热榜素材作为内容创作选题源
- 下载多平台视频素材用于二次创作

## 场景标签

`AI 写作` `语音合成` `视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L16: 一个集微信小程序 + FastAPI 后端 + React 前端的 **AI 内容创作全栈平台**，支持热点采集、AI 内容生成（文章/视频/数字人）、多平台自动发布。
> L44: - **工作流引擎** — 7 步 Agent 流水线（热点→脚本→分镜→合成→质检→适配→发布）

## 星数曲线

```mermaid
xychart-beta
    title "anbeime/ai-trend-publish 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-16", "2026-12-18", "2026-12-28"]
    y-axis "stars" 25 --> 28
    line [26, 27, 26, 27]
```

2026-11-29 26 → 2026-12-28 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c769c11f2a1c` · [字段定义](../../DATASET.md)*
