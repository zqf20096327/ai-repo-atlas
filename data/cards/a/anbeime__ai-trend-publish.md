# anbeime/ai-trend-publish

⭐ 28 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/anbeime/ai-trend-publish) · [官网](https://ai-trend-publish.vercel.app) · 个人维护 · 中文 README

**给自媒体创作者的热点采集与 AI 内容生成发布全栈平台**

由微信小程序、FastAPI 后端、React 前端组成的 AI 内容创作平台，从四个已合并项目重构而来。流程覆盖热点采集（Miyucaicai 热榜、V2EX、微博、知乎）、7 步 Agent 工作流生成文案/语音/图片/数字人视频，以及微信公众号草稿箱 API 与小红书 Cookie 认证的自动发布；抖音、B站、Twitter/X 通道仍在开发中。内嵌 cobalt 引擎支持多平台媒体下载。支持 pip/npm 手动部署与 Docker Compose 一键部署，需 PostgreSQL 与 Redis。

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
- 文案、TTS、图片、数字人视频四类 AI 内容生成
- 微信公众号与小红书自动发布通道
- 内嵌 cobalt 引擎下载 9+ 平台媒体

## 适用场景

- 采集各平台热点并自动生成公众号/小红书内容
- 批量生成带语音或数字人的短视频
- 一键部署后定时推送 AI 热点文章

## 场景标签

`工作流自动化` `AI 写作` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L16: 一个集微信小程序 + FastAPI 后端 + React 前端的 **AI 内容创作全栈平台**，支持热点采集、AI 内容生成（文章/视频/数字人）、多平台自动发布。
> L39: ### AI 内容生成
> L44: - **工作流引擎** — 7 步 Agent 流水线（热点→脚本→分镜→合成→质检→适配→发布）

## 星数曲线

```mermaid
xychart-beta
    title "anbeime/ai-trend-publish 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-18", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 25 --> 29
    line [26, 27, 26, 27, 28, 28]
```

2026-12-03 26 → 2027-01-02 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5ff8cf8a0e10` · [字段定义](../../DATASET.md)*
