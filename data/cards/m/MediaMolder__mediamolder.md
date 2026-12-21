# MediaMolder/mediamolder

⭐ 113 · Go · LGPL-2.1 · 推送 2026-12-19 · [GitHub](https://github.com/MediaMolder/mediamolder) · 个人维护

**FFmpeg 的图形化重设计：JSON 图配置的媒体处理引擎**

以 Go 编写的媒体处理引擎，复用 FFmpeg 的 libav* 库，用 JSON 图文件与浏览器内拖拽 GUI 取代命令行字符串。功能包括：导入/导出 FFmpeg 命令行、运行前静态+探测校验与一键自动修复、逐节点实时指标（Prometheus/OTEL/SSE）、自适应闭环实时控制器（线程/预设/丢帧/缓冲）、多轨时间线视频编辑、码流头分析、Camera-RAW 解码。AI 相关能力以内置节点形式提供：YOLOv8 目标与人脸检测、whisper.cpp 语音转写、Vidi 2.5 场景理解、TwelveLabs 云端视频理解。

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

- 浏览器内拖拽图编辑器，支持 FFmpeg 命令行双向转换
- 运行前图校验与一键自动修复（去隔行/HDR 色调映射/硬件边界等）
- 实时自适应控制器：500ms 闭环调节线程、预设与丢帧
- AI 节点：YOLOv8 检测、whisper.cpp 转写、Vidi 2.5 与 TwelveLabs 集成

## 适用场景

- 用可视化图编辑方式构建和运行复杂的音视频转码流水线
- 为直播/HLS 点播等长时任务启用实时自适应码率控制
- 在媒体处理图中直接加入目标检测、人脸识别或语音转写节点
- 将现有 FFmpeg 命令导入 GUI 进行查看、校验和修改

## 场景标签

`图像视频处理` `目标检测` `人脸识别` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: **MediaMolder is a ground-up redesign of FFmpeg’s interface and orchestration layers.** It uses the same battle-test
> L161: For local, offline speech-to-text, the built-in `whisper_stt` node transcribes an audio stream to timestamped subt
> L159: For cloud-hosted video understanding — index, search, caption, and embed clips via the TwelveLabs Marengo and Pega

## 星数曲线

```mermaid
xychart-beta
    title "MediaMolder/mediamolder 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 112 --> 114
    line [113, 113]
```

2026-11-22 113 → 2026-12-21 113（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3e3b8ff0e4a3` · [字段定义](../../DATASET.md)*
