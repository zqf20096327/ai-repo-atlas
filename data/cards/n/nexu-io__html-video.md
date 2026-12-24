# nexu-io/html-video

⭐ 5,050 · HTML · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/nexu-io/html-video) · [官网](https://open-design.ai/html-video) · 组织维护 · 中文 README

**让编码 agent 把 HTML/CSS/数据在本地渲染成 MP4 视频的工具**

html-video 是一个本地运行的 HTML→视频渲染工具：通过 content-graph 把文章链接、GitHub 仓库或 prompt 变成多帧分镜，由可插拔渲染引擎（当前为 Hyperframes：headless Chromium 逐帧录制 + ffmpeg/libx264 编码）在本机导出真实 MP4。提供本地浏览器 Studio 与 CLI 两种入口，内置 21 个带 YAML 清单的模板，支持从 PATH 自动检测并切换 14 种编码 agent，可选接入 MiniMax 生成配乐与旁白。Apache-2.0 许可，无按次渲染费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 种编码 agent 经 PATH 自动检测，可在 Studio 顶栏切换
- Hyperframes 引擎经 headless Chromium + ffmpeg（libx264）本地渲染 MP4
- 21 个模板均带 template.html-video.yaml 清单，含 SPDX 许可来源记录
- 可选 MiniMax 配乐与 TTS 旁白，混音进导出的 MP4

## 适用场景

- 粘贴公众号文章链接生成分场景解读视频
- 为 GitHub 仓库生成项目介绍视频
- 用 agent 填充模板做产品宣传短片与数据可视化动画

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: > **HTML becomes video — on your laptop.** Bring your local coding agent (Open Design · Windsurf CLI · Trae CLI · Cl
> L66: > **Status:** the pluggable-engine architecture is in place, and the **Hyperframes engine is fully wired up and ren
> L73: |**Real MP4 render**|Headless Chromium records the animated HTML and ffmpeg encodes it (libx264) — locally, no clou

## 星数曲线

```mermaid
xychart-beta
    title "nexu-io/html-video 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4900 --> 5063
    line [4913, 4927, 4932, 4941, 4939, 4949, 4958, 4967, 4974, 4986, 4991, 4992, 4997, 5009, 5018, 5022, 5024, 5027, 5030, 5033, 5035, 5037, 5044, 5045, 5050]
```

2026-11-25 4,913 → 2026-12-24 5,050（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `888c447a438c` · [字段定义](../../DATASET.md)*
