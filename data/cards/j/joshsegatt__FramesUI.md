# joshsegatt/FramesUI

⭐ 3 · JavaScript · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/joshsegatt/FramesUI) · [官网](https://joshsegatt.github.io/FramesUI/) · 个人维护

**本地生成 AI 图像与视频的桌面应用，用户无需云端**

面向本地用户的图像与视频生成桌面应用：文生图/图生图、视频生成（Wan 2.2、LTX 2.3）、放大、编辑、抠背景、扩图换光、口型视频、音乐与 Instagram 轮播帖制作。首次启动自动安装 Python、PyTorch 及依赖，按显卡型号（NVIDIA RTX/GTX、AMD RX 7000/9000）推荐模型并检查兼容性；节点编辑器可打开 ComfyUI .json 工作流。可选通过用户自己的 OpenRouter 账号调用付费模型。Windows 提供安装包，Linux 提供 AppImage 与 .deb。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 首次打开自动安装引擎（Python、PyTorch、依赖库）并显示进度
- 270+ 按目标分类的工作流模板，标注是否适配用户显卡
- 节点编辑器兼容 ComfyUI .json（含 .png 内嵌工作流），保存为 .frames
- 多语言界面含简体中文，支持 OpenRouter 付费模型（按请求计价）

## 适用场景

- 在自己的显卡上生成和编辑图像、视频，不走云端排队
- 用简单模式或节点编辑器搭建与复用 ComfyUI 工作流
- 批量放大、抠背景或编辑整个文件夹的图片
- 制作带品牌样式、含字幕与话题标签的 Instagram 轮播帖

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5:  AI images and video on your own computer.
> L6:  Local by default, no subscription, no server queue: your graphics card does the work.
> L44: No model yet? FramesUI suggests one that fits your card: one click downloads it and makes your first image. Downloa

## 星数曲线

```mermaid
xychart-beta
    title "joshsegatt/FramesUI 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e48295f9cc6d` · [字段定义](../../DATASET.md)*
