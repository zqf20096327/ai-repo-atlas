# imagine-art/OpenKrea

⭐ 19 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/imagine-art/OpenKrea) · [官网](https://imagine-art.github.io/OpenKrea/) · 组织维护

**开源浏览器端图像创作工作室：实时绘画、生成、放大与关键帧动画**

ImagineArt 开源的浏览器创作工作室，提供实时画布（绘制即预览）、图像生成、抠图、SVG 描摹、Motion Studio 关键帧动画、短视频剪辑以及可复用的图像工作流节点图。模型接入分三种路径：浏览器内置滤镜与模型、本地 ComfyUI/Node.js runner 运行本地模型（密钥留在本机）、或自带 ImagineArt/fal/Replicate 等 API key。作品存于浏览器 IndexedDB，需自行下载备份。提供 macOS/Windows/Linux 安装包、Docker 与源码运行方式。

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

- 实时画布：边画边出预览，支持 Riso 等滤镜与 PNG 导出
- 三种生成路径：浏览器滤镜/本地模型（ComfyUI、Wan）/自带 provider key
- Motion Studio 关键帧动画与短视频剪辑、可复用图像工作流
- 绘画描摹导出 SVG 矢量图

## 适用场景

- 在浏览器里边画边生成实时图像效果
- 用节点工作流给图片批量套滤镜并可复用
- 做文字或图片的关键帧动画与短视频
- 用本地 ComfyUI 模型免 API 费生成图像

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3:  Draw, animate and build reusable image workflows in OpenKrea, an open-source browser studio by ImagineArt.
> L54: |Images|Draw, edit, remove backgrounds and generate pixel art|Generate and redraw with ComfyUI|Generate from text w
> L58: Browser models may download files on first use. The local runner connects to separately installed models and keeps 

## 星数曲线

```mermaid
xychart-beta
    title "imagine-art/OpenKrea 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-30 18 → 2027-01-02 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1972015679a3` · [字段定义](../../DATASET.md)*
