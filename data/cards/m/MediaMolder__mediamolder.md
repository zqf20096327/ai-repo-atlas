# MediaMolder/mediamolder

⭐ 113 · Go · LGPL-2.1 · 推送 2026-12-06 · [GitHub](https://github.com/MediaMolder/mediamolder) · 个人维护

**以可视化图编辑替代 FFmpeg 命令行的媒体处理引擎**

对 FFmpeg 的接口与编排层进行的重设计：底层沿用 libavcodec/libavformat/libavfilter 等库，把命令行字符串替换为 JSON 定义的处理图，配浏览器中的拖拽式图编辑器、运行前校验与一键自动修复、逐节点实时指标（Prometheus/OpenTelemetry/HTTP SSE）以及 --realtime 自适应闭环控制器（线程、preset、丢帧、缓冲调节）。支持导入/导出 FFmpeg 命令行、远程与分布式执行，并以纯 Go Processor 接口扩展节点，内置 YOLOv8 检测、whisper.cpp 转写、Vidi 2.5 分析、TwelveLabs 节点、LibRaw 相机 RAW 解码与多轨时间线编辑。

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

- JSON 声明式媒体处理图，浏览器拖拽式图编辑器，可与 FFmpeg 命令行互转
- 运行前静态+probe 校验，错误一键自动修复
- 实时编码自适应闭环控制与逐节点性能指标（Prometheus/OTEL/SSE）
- 纯 Go Processor 接口扩展：YOLO 检测、whisper.cpp 语音转写、Vidi 2.5、TwelveLabs、LibRaw RAW 解码等内置节点

## 适用场景

- 把已有 FFmpeg 命令导入 GUI 可视化编辑与校验后再运行
- 直播/HLS/DASH 场景下保持实时编码不掉帧
- 在媒体处理图中插入目标检测、语音转写、场景理解节点
- 不用外部 NLE 在作业图内完成剪辑、转场与音频交叉淡化

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: **MediaMolder is a ground-up redesign of FFmpeg’s interface and orchestration layers.** It uses the same battle-test
> L145: Custom processing logic — object detection, AI filters, scene detection,
> L161: For local, offline speech-to-text, the built-in `whisper_stt` node transcribes an audio stream to timestamped subt

## 星数曲线

```mermaid
xychart-beta
    title "MediaMolder/mediamolder 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 111 --> 114
    line [112, 113, 113]
```

2026-11-07 112 → 2026-12-07 113（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `1e36027d3dbe` · [字段定义](../../DATASET.md)*
