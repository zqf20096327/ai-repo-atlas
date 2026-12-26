# anbeime/ai-trend-publish

⭐ 26 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/anbeime/ai-trend-publish) · [官网](https://ai-trend-publish.vercel.app) · 个人维护 · 中文 README

**面向内容创作者的 AI 热点采集与多平台自动发布平台**

由微信小程序、FastAPI 后端与 React 前端组成的全栈内容平台：热点采集模块读取 Miyucaicai AI 热榜、V2EX、微博热搜、知乎热榜等数据源；AI 生成模块支持 LLM 文案、TTS 语音（含音色克隆）、AI 图片与数字人视频，通过 7 步 Agent 工作流串联；发布模块当前支持微信公众号草稿箱 API 与小红书 Cookie 认证发布，另内嵌 cobalt 引擎提供多平台媒体下载。提供 pip/npm 源码启动与 Docker Compose 一键部署。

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
- 微信公众号与小红书自动发布，抖音/B站/X 通道开发中
- 内嵌 cobalt 引擎下载 21+ 平台媒体
- 支持 GLM-4、SiliconFlow、WaveSpeed、火山引擎 Ark 等服务

## 适用场景

- 自动采集 AI/科技热点并生成公众号文章
- 生成带语音与数字人的短视频并发布到小红书
- 一键下载多平台素材用于内容二次创作

## 场景标签

`工作流自动化` `AI 写作` `语音合成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L40: - **LLM 文案** — GLM-4.7、Agnes、自定义 OpenAI 兼容模型
> L44: - **工作流引擎** — 7 步 Agent 流水线（热点→脚本→分镜→合成→质检→适配→发布）
> L49: |微信公众号|✅|草稿箱 API (素材上传 + 创建草稿)|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9bf992920474` · [字段定义](../../DATASET.md)*
