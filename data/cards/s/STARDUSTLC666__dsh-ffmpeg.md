# STARDUSTLC666/dsh-ffmpeg

⭐ 21 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/STARDUSTLC666/dsh-ffmpeg) · [官网](https://github.com/STARDUSTLC666/dsh-suite) · 个人维护 · 中文 README

**给 DeepSeek Harness 添加 FFmpeg 音视频剪辑工具的插件**

DSH（DeepSeek Harness）插件，将本机 FFmpeg/FFprobe 封装为可被助手调用的工具集：先探测媒体参数并生成分镜总览图，再执行时间段裁切、多片段拼接、面向微信/网页分享的 H.264 预设转码、烧录 .srt/.ass 字幕、抽帧、导出 GIF、倍速/音量/旋转调节。默认不覆盖源文件，路径以当前会话工作区为基准。通过 DSH 插件面板或 dsh plugin 命令安装，要求宿主 >=0.2.2-rc.3 且本机已装 ffmpeg/ffprobe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 媒体探测与带时间戳的分镜总览图，辅助挑选剪辑点
- 剪辑、拼接与 H.264 预设转码（微信/网页分享场景）
- 烧录 .srt/.ass 字幕、抽帧、导出 GIF、倍速与音量调节
- 默认保留源文件不覆盖

## 适用场景

- 从长视频截取片段并压缩成适合分享的 MP4
- 把字幕文件烧录进视频
- 将视频片段导出为 GIF 动图
- 让助手代为完成转码、拼接等媒体处理任务

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: 先用本机 FFprobe 查看时长、画面尺寸和音轨，再让 DeepSeek Harness 调用 FFmpeg 剪辑、拼接或转码。也可以提取静帧或调整音量，默认保留源文件。需要 DSH `>=0.2.2-rc.3`。
> L26: 在 DSH 桌面版「插件」面板安装 `dsh-ffmpeg`，或使用命令行：

## 星数曲线

```mermaid
xychart-beta
    title "STARDUSTLC666/dsh-ffmpeg 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-15", "2026-12-21", "2026-12-22"]
    y-axis "stars" 16 --> 22
    line [17, 19, 20, 19, 20, 21, 20, 21, 21]
```

2026-11-23 17 → 2026-12-22 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e09a1ca17634` · [字段定义](../../DATASET.md)*
