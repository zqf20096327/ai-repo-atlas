# T8mars/Comfyui-Strata-T8

⭐ 30 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/T8mars/Comfyui-Strata-T8) · 个人维护 · 中文 README

**把 Strata 本地语言/视觉推理接入 ComfyUI 的节点集**

一组 ComfyUI 自定义节点，通过独立进程调用 Strata 运行包的本地推理服务，提供文本/提示词生成、结构化分镜 JSON、图片描述与 OCR、视频采样分析、语音转录（SRT/时标 JSON）等 14 个节点。节点与运行包独立发行：本仓库不含模型与推理引擎，需另装 Windows 整合包或连接 external 服务；同卡模式在推理结束后确认引擎退出再交还显存给下游绘图节点。模型从 ModelScope/镜像/Hugging Face 获取并校验 SHA256。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个节点覆盖文本、结构化分镜、视觉、视频与语音转录
- Full Video Analyze 全程分段分析，总帧数可超 64 并输出覆盖率报告
- managed 托管模式自动生成本机 API key，external 模式连接已部署服务
- GPU 交接机制：推理结束后确认引擎退出，释放显存给下游绘图

## 适用场景

- 在 ComfyUI 工作流里用本地视觉模型做图片反推提示词
- 长视频分段采样分析并融合时标对白生成报告
- 为绘图工作流批量生成分镜 JSON 与正负提示词
- 视频转文字输出 SRT 字幕后接入音画联合分析

## 场景标签

`图像生成` `OCR` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: 将 Strata 的本地语言与视觉推理接入 ComfyUI：提示词生成、结构化分镜、图片描述、视频采样分析与批量工作流。Strata 使用独立进程；同卡模式在推理结束后确认引擎退出，再交给下游绘图节点。
> L7: **节点与运行包独立发行。** 本仓库不含模型、Python 或推理引擎；Strata-T8 整合包 提供 Python、依赖、CUDA/HIP 引擎，VisionReady 另含视觉权重与配置。
> L66: |---|---|

## 星数曲线

```mermaid
xychart-beta
    title "T8mars/Comfyui-Strata-T8 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-19", "2026-12-30"]
    y-axis "stars" 25 --> 31
    line [27, 26, 27, 28, 29, 30]
```

2026-12-01 27 → 2026-12-30 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3bed51143f45` · [字段定义](../../DATASET.md)*
