# hector-ai-91/video-podcast-clipper

⭐ 16 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/hector-ai-91/video-podcast-clipper) · 个人维护

**把长视频自动切成竖屏短片的本地剪辑流水线，供创作者与 AI agent 调用**

本地运行的 Python 脚本流水线：先用 faster-whisper 转录，再按 8 维度评分表（最低 65/100）选取片段，用 MediaPipe FaceLandmarker 逐帧人脸追踪实现 9:16 智能裁切，经 Remotion 渲染逐词动画字幕，最后按 YouTube Shorts/TikTok/Instagram Reels 的编码参数导出。附带静态 HTML 审阅页收集带时间戳的评论。全部本地执行、无 API 费用；可作为 Claude Code、Cursor、Codex 等 agent 的技能加载，也可独立按脚本分步运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 维度评分表选段（阈值 65/100）及 v2 短视频矩阵
- MediaPipe 468 点人脸网格驱动的逐帧竖屏裁切，自动处理分屏
- Remotion 渲染三种动画字幕风格，自动剔除填充词
- 审阅页支持锚定到秒的评论并以 JSON 回传

## 适用场景

- 把 60 分钟播客自动产出 8-12 条竖屏短片
- 内容营销机构批量为客户视频切片
- 让 AI 编码 agent 代跑整个切片流水线
- 团队通过审阅页标注需要修改的精确秒数

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Turn long-form video into viral vertical clips.** Face-tracked smart crop follows the speaker. An 8-dimension neur
> L15: Video Podcast Clipper scores every segment the way a brain does — using an 8-dimension model informed by Meta's Tri
> L17: Then it tracks the speaker's face with MediaPipe so the vertical crop follows them — no manual repositioning. Capti

## 星数曲线

```mermaid
xychart-beta
    title "hector-ai-91/video-podcast-clipper 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-12", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-03 14 → 2027-01-02 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `151d2a98b9c7` · [字段定义](../../DATASET.md)*
