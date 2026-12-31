# hulutech-web/novel-video-workflow

⭐ 360 · Go · 推送 2026-12-21 · [GitHub](https://github.com/hulutech-web/novel-video-workflow) · [官网](https://yadou.net) · 组织维护 · 中文 README

**本地运行的 AI 小说转短剧流水线：分镜、配音、生图、导出剪映**

以 Go 编写的本地流水线工具，把小说章节自动拆成分镜，逐镜头生成英文绘图提示词（LM Studio）、克隆音色配音（IndexTTS 2.5）、本地生图（Ming-Image sd-server），并按实测音频时长生成字幕与时间轴，记录到 SQLite，一键导出剪映草稿工程。提供 CLI、Web 控制台与 MCP 三种入口，7 个阶段均可断点续跑。运行需自备三个本地依赖服务与约 16GB 模型文件，目标平台为 Apple Silicon macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 阶段流水线（准备/分镜/配音/生图/字幕/数据库/剪映导出），支持断点续跑
- 全程本地模型：LM Studio、Ming-Image sd-server、IndexTTS 2.5，不依赖云端 API
- 自动生成剪映草稿并适配 App Sandbox 的素材路径重写
- CLI + Web 控制台 + MCP 工具三种调用入口

## 适用场景

- 把自己的小说章节批量生成分镜配音短剧草稿
- 在 Apple Silicon 本机离线跑通文生图与声音克隆流程
- 用剪映打开自动生成的草稿继续剪辑成片

## 场景标签

`图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: 一个本地运行的 AI 小说短剧生产流水线：把小说章节自动拆成分镜，逐镜头生成配音与画面，按实测音频时长生成字幕与时间轴，记录到 SQLite，并一键导出可直接在剪映中打开的草稿工程。
> L14: - **本地模型全家桶**：分镜提示词用 LM Studio（`Z-Image-Engineer-V6`），生图用本地 sd-server（Ming-Image 0.2 Design），配音用 IndexTTS 2.5（声音克隆，
> L19: - **CLI + MCP 双入口**：既可以用命令行批处理，也可以作为 MCP 工具供 AI 代理调用。

## 星数曲线

```mermaid
xychart-beta
    title "hulutech-web/novel-video-workflow 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 349 --> 361
    line [350, 352, 353, 354, 356, 359, 360, 360]
```

2026-12-02 350 → 2026-12-31 360（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `e0d7f4e29de4` · [字段定义](../../DATASET.md)*
