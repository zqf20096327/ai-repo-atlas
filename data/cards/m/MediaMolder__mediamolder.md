# MediaMolder/mediamolder

⭐ 113 · Go · LGPL-2.1 · 推送 2026-12-23 · [GitHub](https://github.com/MediaMolder/mediamolder) · 个人维护

**Go 语言实现的 FFmpeg 可视化重构引擎，内置 AI 媒体节点**

基于 libav* 库（libavcodec/libavformat/libavfilter 等）重构 FFmpeg 的接口与编排层：以 JSON 文件定义处理图，提供浏览器端拖拽式图形编辑器、运行前静态+探测校验与一键自动修复、逐节点性能指标（Prometheus/OTEL/SSE）以及 --realtime 自适应闭环控制器（线程/preset/丢帧/缓冲调节）。支持导入与导出 FFmpeg 命令行。AI 能力以图节点形式内置：whisper.cpp 语音转写、YOLOv8 目标/人脸检测、Vidi 2.5 与 TwelveLabs 视频理解服务接入。安装方式为 brew（窗口外 L296）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON 图定义 + 浏览器拖拽式 GUI，支持 FFmpeg 命令行双向导入导出
- 运行前校验图拓扑/编解码兼容性并一键自动修复
- --realtime 自适应闭环控制器（线程、preset、丢帧、缓冲）
- 内置 whisper.cpp 转写、YOLOv8 检测、Vidi 2.5 与 TwelveLabs 节点

## 适用场景

- 用可视化界面构建和校验 FFmpeg 转码/滤镜处理图
- 为直播、HLS/DASH 播出发送实时自适应编码任务
- 在媒体处理图中直接嵌入语音转写或目标检测节点
- 对 H.264/H.265/AV1 码流做 NAL 单元级 trace 分析

## 场景标签

`语音识别` `目标检测` `人脸识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **The modern media processing engine that gives you 100% of FFmpeg's power and performance — with a visual editor, b
> L9: **MediaMolder is a ground-up redesign of FFmpeg’s interface and orchestration layers.** It uses the same battle-test
> L157: For multimodal scene understanding — captions, temporal grounding, edit plans, QA — the built-in `vidi_analyzer` n
> L161: For local, offline speech-to-text, the built-in `whisper_stt` node transcribes an audio stream to timestamped subt

## 星数曲线

```mermaid
xychart-beta
    title "MediaMolder/mediamolder 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 112 --> 114
    line [113, 113]
```

2026-11-25 113 → 2026-12-24 113（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `59cff725456b` · [字段定义](../../DATASET.md)*
