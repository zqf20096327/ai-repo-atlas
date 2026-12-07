# 1113800942/comfy-h3md-director

⭐ 71 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/1113800942/comfy-h3md-director) · [官网](https://registry.comfy.org/nodes/comfyui-h3md-director) · 个人维护 · 中文 README

**ComfyUI 节点集：用 MiniMax H3 单次生成 2 分钟以上 1080p 长视频**

ComfyUI 自定义节点包，围绕 MiniMax H3 模型做长视频生成：在可视化 Director 中规划多镜头，接续镜头经 CCW（Chained Context Windows）在同一时间线上渲染以避免接缝与漂移；支持每镜头 LoRA、参考视频运动复用（depth + SAM3 + Fun ControlNet）、局部重绘数秒片段、磁盘缓存续跑与按 VRAM 自动切分。不包含模型权重，需 ComfyUI 0.43+（无缝长视频需 0.44+），另提供供 Claude Code/Codex/Cursor 等 agent 使用的提示词 skill。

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

- CCW 链式上下文窗口：接续镜头单时间线渲染，无接缝、无双重图像
- redraw/rerun_segments 局部修复：只重渲出错片段或数秒内容，缓存复用
- 运动复用：参考视频经 depth+SAM3+Fun ControlNet 驱动动作
- lowres_anchor 抑制长镜头色彩漂移；按 VRAM 自动切分与磁盘缓存

## 适用场景

- 在 ComfyUI 中生成 2 分钟以上的多镜头 1080p 视频
- 用参考视频驱动动作、自己的照片决定角色外观
- 对已生成的长视频做局部片段重绘修复
- 与锁定歌曲对嘴型的音乐视频制作

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: Long, multi-shot MiniMax H3 video in ComfyUI — **2+ minutes at 1080p in one run**. Plan shots in a visual Director;
> L35: - **Seamless long video (0.4.0, CCW)**: tick one switch on the Director and continued shots are rendered together o
> L60: 2. You need a ComfyUI version with MiniMax H3 support (0.43 or newer; **0.44 or newer for Seamless long video**).

## 星数曲线

```mermaid
xychart-beta
    title "1113800942/comfy-h3md-director 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 77
    line [8, 17, 20, 21, 23, 24, 26, 30, 31, 32, 33, 35, 55, 60, 62, 63, 67, 69, 70, 71, 71]
```

2026-11-02 8 → 2026-12-07 71（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ce6a34087dfb` · [字段定义](../../DATASET.md)*
