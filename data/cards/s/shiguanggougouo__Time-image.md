# shiguanggougouo/Time-image

⭐ 21 · JavaScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/shiguanggougouo/Time-image) · 个人维护 · 中文 README

**面向 ComfyUI 用户的图像工具节点套装（19 个）**

Time image 是一套 ComfyUI 自定义节点（当前版本 2.8.0），提供提示词+参考图+分辨率组合、图像/遮罩尺寸对齐、全景图查看器、缓存清理、三版偏移修复合成、完成提示音、文字标签、存在判断、随机种、图像对比与多图排版等节点，另有浮动图像库按钮。合成功能基于 OpenCV 实现，不下载模型权重；通过 ComfyUI Manager、Git URL 或 comfy 命令行安装，重启 ComfyUI 后生效。授权为专有个人使用许可，禁止修改后重新分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个节点覆盖提示词管理、尺寸对齐、合成、调试与显示等环节
- 偏移修复提供三个版本：SIFT 配准、DIS 光流、LAB 颜色匹配等机制
- 不下载模型权重，合成器使用 ComfyUI 环境已提供的 OpenCV
- 支持 ComfyUI Manager、Git URL、comfy 命令行三种安装途径

## 适用场景

- 为 AI 图像生成工作流统一管理提示词、参考图与生成尺寸
- 将 AI 编辑结果与原图合成，保留背景原色
- 对齐图像尺寸以适配 SD/SDXL 或 patch-14 类模型的倍数要求
- 在工作流中做图像对比、调试显示与缓存清理

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: Time image 是一个包含 **十九个 ComfyUI 节点** 的小套装（当前版本 **2.8.0**）。整套节点默认使用统一的深绿色系，也可以在画布上单独调整某个节点的颜色。下面按顺序介绍提示词、图像与分辨率节点、图像和遮
> L26: 这些节点不需要下载模型或模型权重。图像合成器使用 OpenCV；当前 ComfyUI 环境已提供，无需另行安装。如果移植到没有 OpenCV 的环境，需要在该 ComfyUI 的 Python 环境安装 `opencv-pytho
> L30: 1. 在 ComfyUI Manager 中搜索 **Time image** 并安装；也可以用 **Install via Git URL** 填 `https://github.com/shiguanggougouo/Time

## 星数曲线

```mermaid
xychart-beta
    title "shiguanggougouo/Time-image 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 22
    line [4, 7, 10, 11, 12, 13, 14, 16, 17, 18, 19, 20, 21, 21]
```

2026-11-26 4 → 2026-12-25 21（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `43fbfae61b83` · [字段定义](../../DATASET.md)*
