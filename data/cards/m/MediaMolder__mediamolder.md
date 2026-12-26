# MediaMolder/mediamolder

⭐ 113 · Go · LGPL-2.1 · 推送 2026-12-25 · [GitHub](https://github.com/MediaMolder/mediamolder) · 个人维护

**给媒体处理用户的 FFmpeg 可视化重设计引擎，内置 AI 检测与转写节点**

用 Go 重写 FFmpeg 的接口与编排层，底层复用 libav* 库，把命令行替换为 JSON 定义的处理图。提供浏览器拖拽 GUI、运行前校验与一键修复、逐节点指标（Prometheus/OTEL）、500ms 自适应实时控制器。内置 YOLOv8 目标/人脸检测、whisper.cpp 语音转文字、Vidi 2.5 场景分析、TwelveLabs 节点及 LibRaw RAW 解码；支持 FFmpeg 命令行双向导入导出与远程/分布式执行。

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

- JSON 定义处理图 + 浏览器拖拽 GUI，FFmpeg 命令行可双向转换
- 内置 whisper.cpp 本地语音转文字节点，输出 SRT/VTT/JSON/TXT
- 内置 YOLOv8 目标检测与 YOLOv8-face 人脸检测节点
- 运行前静态+probe 校验，含一键自动修复建议

## 适用场景

- 用可视化图替代手写 ffmpeg 命令做转码与滤镜处理
- 直播/HLS 场景下用实时自适应控制器保持编码进度
- 对视频流跑本地目标/人脸检测或离线字幕生成
- 导入已有 ffmpeg 命令行进行校验、编辑与性能观测

## 场景标签

`语音识别` `人脸识别` `图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: **MediaMolder is a ground-up redesign of FFmpeg’s interface and orchestration layers.** It uses the same battle-test
> L145: Custom processing logic — object detection, AI filters, scene detection,
> L161: For local, offline speech-to-text, the built-in `whisper_stt` node transcribes an audio stream to timestamped subt

## 星数曲线

```mermaid
xychart-beta
    title "MediaMolder/mediamolder 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 112 --> 114
    line [113, 113]
```

2026-11-27 113 → 2026-12-26 113（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `604ed746db34` · [字段定义](../../DATASET.md)*
