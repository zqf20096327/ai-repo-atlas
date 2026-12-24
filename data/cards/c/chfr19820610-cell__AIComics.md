# chfr19820610-cell/AIComics

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/chfr19820610-cell/AIComics) · [官网](https://chfr1982.gumroad.com) · 个人维护 · 中文 README

**本地运行的 AI 漫剧生成流水线：故事到成片发布**

以 Python 包（aicomic CLI）为核心的漫剧生产系统：写剧本/导入小说→拆分镜→ComfyUI+SDXL 生成关键帧→角色四视图与 Triple-Lock 一致性约束→Piper TTS 配音与字幕翻译→FFmpeg/Blender 渲染合成→多平台发布。附质量门禁（17 项检查）、Drift Gate 防偏移、伪影检测、成本仪表盘等控制模块，并有 FastAPI Web API 与 Electron 桌面端。生成依赖 ComfyUI 及视频模型 provider（Kling/Seedance/Wan，云端轻量模式全走 API）。商业化在 Gumroad 销售成片与手册，仓库本身免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 故事→分镜→生成→配音→发布的完整流水线，全本地运行
- 质量门禁 17 项检查（参数/运动/客观/目检）与 Drift Gate 防偏移
- 2D/2.5D/3D 三线渲染（ffmpeg/Blender/Tripo+Mixamo）
- Docker 部署含 7 个 compose 文件与云端轻量模式

## 适用场景

- 一人批量产出动漫风格短剧并发布到多平台
- 将小说文本批量转为分镜计划与成片
- 对 AI 生成的视频做连续性与伪影质检

## 场景标签

`视频生成` `图像生成` `语音合成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L138: AIComics 是一个**全本地运行**的 AI 漫剧创作系统。v5.1 已支持从故事到发布的完整管线 + MLLM 智能层 + 质量控制闭环 + Agent 架构：
> L144: |🎨 **出画面**|每个分镜生成动漫风格的关键帧图片 + 角色四视图|ComfyUI + SDXL|
> L3: > **写故事 → 拆镜头 → AI 生成 → 配音 → 发布，全自动一人公司视频工厂**

## 星数曲线

```mermaid
xychart-beta
    title "chfr19820610-cell/AIComics 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-24"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-11-25 25 → 2026-12-24 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `90266ef7af87` · [字段定义](../../DATASET.md)*
