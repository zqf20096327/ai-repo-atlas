# nzeronfourme/MovieShort-AI

⭐ 27 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/nzeronfourme/MovieShort-AI) · [官网](https://t.me/github_raskopki) · 个人维护

**为 YouTube Shorts 创作者自动从电影剪辑竖屏短视频**

面向 YouTube Shorts 内容创作者的自动化剪辑工具：输入完整电影后按管线执行场景检测、整片转录、LLM 评分选段、9:16 竖屏裁剪、词级字幕叠加与模糊背景填充，输出 1080×1920 视频。提供 Gradio 网页界面（localhost:7860），含上下文/标准/手动三种模式、批量处理、俄英双语界面及防 Content ID 检测的镜像+对比度选项。LLM 评分依赖外部 API key，标准模式无需 API key。Windows 通过 setup.bat 一键安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景检测→转录→LLM 评分→竖裁→字幕的全自动管线
- LLM 按块批量评分（1-10）并生成片段名称，支持 1M 上下文模型按 4 块一批
- OpenCV 人脸+HOG 行人检测实现智能取景居中
- GPU 自动检测：CUDA→float16→CPU int8 逐级回退

## 适用场景

- 批量把长电影切成适合 YouTube Shorts 的竖屏片段
- 无需手动挑时间码，让 LLM 自动选取对白密集的精彩片段
- 给剪辑自动加词级时间戳字幕并适配 9:16 版式

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Automatic movie clipping for YouTube Shorts** — intelligently extracts the best moments from full-length movies, c
> L20: - Scene detection → transcription → LLM scoring → vertical crop → subtitles
> L113: 1. **Scene detection** — PySceneDetect finds boundaries by frame changes

## 星数曲线

```mermaid
xychart-beta
    title "nzeronfourme/MovieShort-AI 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-21", "2026-12-22", "2026-12-25", "2027-01-02"]
    y-axis "stars" 22 --> 28
    line [23, 24, 25, 26, 27, 27]
```

2026-12-04 23 → 2027-01-02 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f0983c8e2024` · [字段定义](../../DATASET.md)*
