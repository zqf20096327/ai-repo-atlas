# imagine-art/OpenHiggsfield

⭐ 32 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/imagine-art/OpenHiggsfield) · [官网](https://imagine-art.github.io/OpenHiggsfield/) · 组织维护

**浏览器开源影像工作室：分镜、运镜与时间线剪辑**

ImagineArt 开发的开源浏览器工作室，用于规划镜头、编辑图片与剪辑视频：支持短片分镜规划、照片推镜动画、竖屏裁剪与动态标题。运行方式分四种：浏览器内直接使用（含 Kokoro 配音）、配合 ComfyUI 本地模型生成、自托管完整 Next.js 工作室（需自有库、数据库与团队配置）、以及接入用户自己的 API key 使用付费模型。提供 macOS/Windows/Linux 启动器、源码运行与 Docker 部署，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 浏览器内剪辑、修图、像素画绘制与 Kokoro 配音，无需服务端
- 可配对 ComfyUI 以 Z-Image Turbo 生图或运行 GPU 视频工作流
- BYOK：接入自有 provider key 使用付费模型并比价
- 基于 Yjs 的共享画布与可分享/导入的编辑时间线

## 适用场景

- 按镜头规划短片分镜并管理连续性
- 为静态照片添加缓慢推镜生成动态画面
- 自托管带团队协作的影像工作室
- 在应用内比较各模型价格后选择付费生成服务

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L34: |In your browser|Cut a video, retouch a photo, draw pixel art or generate a voiceover with Kokoro.|
> L35: |With a local model|Pair ComfyUI to generate images with Z-Image Turbo or run a video workflow on your GPU.|
> L63: ImagineArt makes OpenHiggsfield. Browser tools and local models have no per-request service fee. To use a paid mode

## 星数曲线

```mermaid
xychart-beta
    title "imagine-art/OpenHiggsfield 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 29
    line [23, 28, 28]
```

2026-12-30 23 → 2027-01-02 28（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `cc7d42dd73d3` · [字段定义](../../DATASET.md)*
