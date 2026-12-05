# 1113800942/comfy-h3md-director

⭐ 70 · Python · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/1113800942/comfy-h3md-director) · [官网](https://registry.comfy.org/nodes/comfyui-h3md-director) · 个人维护 · 中文 README

**给 ComfyUI 用户的 MiniMax H3 长视频生成节点包**

一组 ComfyUI 自定义节点，围绕 MiniMax H3 模型组织多镜头长视频生成：用可视 Director 规划分镜，CCW（链式上下文窗口）把接续镜头在同一时间线上渲染为无接缝长片，单次运行可产出 2 分钟以上 1080p 视频。支持运动复制（depth+SAM3+Fun ControlNet）、局部重绘几秒片段、lowres_anchor 防长片色彩漂移、按显存自动分块与磁盘缓存续跑。不含模型权重，需自行获取；README 以英文撰写并附中文版链接。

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

- CCW 链式上下文窗口：接续镜头同一时间线渲染，无接缝、无漂移
- 局部重绘：只重渲染出错秒段，其余帧保持不变
- 运动复制：参考视频驱动运动（depth + SAM3 + Fun ControlNet）
- 按显存自动分块、条带平铺、磁盘缓存与断点续跑

## 适用场景

- 在 ComfyUI 里一次生成 2 分钟以上的 1080p 长视频
- 用照片替换实拍视频中的 1-5 个人物并保留动作与口型
- 制作与锁定歌曲对口的音乐视频
- 对成品视频的某几秒修改提示词后局部重绘

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Long, multi-shot MiniMax H3 video in ComfyUI — **2+ minutes at 1080p in one run**. Plan shots in a visual Director;
> L29: - **Long video in one run**: 2–3 minutes at 1080p (measured: a 2 min 20 s music video at 1920×1088 in 2 h 18 min on
> L45: > git clone https://github.com/1113800942/comfy-h3md-director ComfyUI-H3MD-Director

## 星数曲线

```mermaid
xychart-beta
    title "1113800942/comfy-h3md-director 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 2 --> 76
    line [8, 17, 20, 21, 23, 24, 26, 30, 31, 32, 33, 35, 55, 60, 62, 63, 67, 69, 70, 70]
```

2026-11-02 8 → 2026-12-05 70（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d98339eb6b9c` · [字段定义](../../DATASET.md)*
