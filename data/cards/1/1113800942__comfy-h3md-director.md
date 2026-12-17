# 1113800942/comfy-h3md-director

⭐ 81 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/1113800942/comfy-h3md-director) · [官网](https://registry.comfy.org/nodes/comfyui-h3md-director) · 个人维护 · 中文 README

**ComfyUI 节点集：单次运行生成 2 分钟以上 1080p MiniMax H3 长视频**

面向 ComfyUI 用户的 MiniMax H3 长视频生成节点集：以可视化 Director 规划分镜，通过 Chained Context Windows（CCW）把连续镜头在同一条时间线上渲染，消除接缝与色彩漂移；支持分镜多镜头编排、参考视频运动复制（depth + SAM3 + Fun ControlNet）、仅重绘出错片段、按显存自动切分与磁盘缓存断点续跑。不包含 MiniMax H3 权重，模型许可另见 NOTICE.md；提供 prompt skill 供 Claude Code / Codex / Cursor 等 agent 撰写分镜提示词。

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

- CCW 链式上下文窗口：连续镜头单时间线渲染，无接缝、无漂移、无重影
- 只重绘出错的几秒（redraw / rerun_segments），成品段落走磁盘缓存
- 运动复制：参考视频驱动动作，外观来自照片；lowres_anchor 抑制长视频色彩漂移
- 按 VRAM 自动切分、high-res 条带平铺、可选 4B + ClipProj 文本编码器节省 10+ GB

## 适用场景

- 在 ComfyUI 里一次运行生成 2-3 分钟 1080p 多镜头故事片
- 用参考视频把动作迁移到自己的角色照片上
- 对齐固定歌曲生成对口型的音乐视频长片
- 只修复长片中出错的几秒而不整段重渲染

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Long, multi-shot MiniMax H3 video in ComfyUI — **2+ minutes at 1080p in one run**. Plan shots in a visual Director;
> L38: - **Seamless long video (0.4.0, CCW)**: tick one switch on the Director and continued shots are rendered together o
> L63: 2. You need a ComfyUI version with MiniMax H3 support (0.43 or newer; **0.44 or newer for Seamless long video**).

## 星数曲线

```mermaid
xychart-beta
    title "1113800942/comfy-h3md-director 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 19 --> 86
    line [24, 26, 30, 31, 32, 33, 35, 55, 60, 62, 63, 67, 69, 70, 71, 74, 75, 79, 81, 81]
```

2026-11-18 24 → 2026-12-17 81（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `bab6f4a3fda9` · [字段定义](../../DATASET.md)*
