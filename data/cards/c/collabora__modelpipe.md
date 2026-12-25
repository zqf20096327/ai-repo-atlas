# collabora/modelpipe

⭐ 47 · Python · MPL-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/collabora/modelpipe) · [官网](https://collabora.github.io/modelpipe/) · 组织维护

**在 GStreamer/Glass2Glass 管线中运行多种 ML 模型的 Python 元素库**

Collabora 维护的媒体管线库：为检测、跟踪、姿态、深度、分割、OCR、语音识别、TTS、LLM 等任务各提供一个 Python GStreamer 元素，并附带自定义模型所需的基类与推理引擎。用户以 gst-launch 格式书写管线，用 mp-launch 运行；同一模型可通过 engine-name 在 PyTorch、ONNX Runtime、OpenVINO 等 20 余种引擎间切换，并经 CI 做输出一致性测试。安装要求 Ubuntu 24.04 的系统级 GStreamer 组件加 venv，Fedora/Windows/Docker 见 INSTALL.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每任务一个 GStreamer Python 元素，支持 gst-launch 格式管线
- 同一模型可导出后在 20 余种引擎运行，CI 检查引擎输出与 PyTorch 的一致性
- mp-engines 命令查询指定模型的引擎/设备支持并打印每帧耗时基准
- 附带 MCP server 供 agent 调用，以及 webhook/MQTT/Kafka 等周边输出

## 适用场景

- 在视频流中做目标检测、跟踪并录制告警片段
- 对音频做 Whisper 转录与翻译
- 用 Depth Anything V2 做实时深度估计
- 在无 GPU 机器上重放已录制的检测元数据流

## 场景标签

`语音合成` `语音识别` `目标检测` `OCR` · 领域:内容生成

## 证据(README 行号)

> L5: ModelPipe runs a wide variety of ML models in GStreamer and
> L9: ModelPipe provides one Python element per task, plus base classes and inference
> L17:  - object detection and zero-shot detection

## 星数曲线

```mermaid
xychart-beta
    title "collabora/modelpipe 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-25"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-12-13 47 → 2026-12-25 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 low · 依据 README sha `239f6d7b53f8` · [字段定义](../../DATASET.md)*
