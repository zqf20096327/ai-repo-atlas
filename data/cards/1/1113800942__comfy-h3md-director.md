# 1113800942/comfy-h3md-director

⭐ 82 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/1113800942/comfy-h3md-director) · [官网](https://registry.comfy.org/nodes/comfyui-h3md-director) · 个人维护 · 中文 README

**ComfyUI 节点集：单次运行生成 2 分钟以上 1080p MiniMax H3 长视频**

一组 ComfyUI 自定义节点，用于在可视化 Director 中规划多镜头，并在一条时间线上渲染无缝长镜头（0.4.0 起提供 Chained Context Windows，按时间顺序运行重叠窗口并由前一窗口接管重叠区）。支持按镜头 LoRA、深度图驱动的动作复刻、多人换装、局部重绘与分段重跑、磁盘缓存与按显存自动切分。不包含 MiniMax H3 权重，需 ComfyUI 0.43+（无缝长视频需 0.44+）及 16 GB 起步显存的 40/50 系 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CCW 链式上下文窗口：接续镜头在同一条时间线渲染，无接缝与色彩漂移
- 局部重绘：只重绘成片中出错的几秒，或按段号重跑并锁定相邻段
- 动作复刻：参考视频经深度+SAM3+Fun ControlNet 驱动动作，外观来自照片
- 按显存自动切分、high-res 条带平铺、磁盘缓存与断点续跑

## 适用场景

- 在 ComfyUI 里生成 2 分钟以上的 1080p 多镜头故事片
- 按锁定歌曲制作口型同步的音乐视频
- 把参考视频的动作迁移到新角色上
- 成片中某几秒出错时只重绘该片段

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Long, multi-shot MiniMax H3 video in ComfyUI — **2+ minutes at 1080p in one run**. Plan shots in a visual Director;
> L43: - **Repair instead of re-render**: the Control Panel's **redraw** box (or the **H3MD Redraw** node) redraws just a 

## 星数曲线

```mermaid
xychart-beta
    title "1113800942/comfy-h3md-director 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18"]
    y-axis "stars" 21 --> 86
    line [26, 30, 31, 32, 33, 35, 55, 60, 62, 63, 67, 69, 70, 71, 74, 75, 79, 81, 81]
```

2026-11-19 26 → 2026-12-18 81（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1e39c478539b` · [字段定义](../../DATASET.md)*
