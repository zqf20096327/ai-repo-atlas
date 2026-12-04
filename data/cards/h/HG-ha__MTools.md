# HG-ha/MTools

⭐ 1,392 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/HG-ha/MTools) · 个人维护 · 中文 README

**集成音视频/图片/文本处理与本地 MCP 服务的桌面工具集**

基于 Python 与 Flet 的跨平台桌面工具集，覆盖音视频处理、图片编辑、文本操作与编码工具。AI 功能包括语音识别（经 sherpa-onnx 本地运行 SenseVoice/Paraformer）、OCR、AI 证件照与去水印、字幕修复与翻译（经 OpenAI 兼容 API）。内置 Streamable HTTP MCP 服务，开启后可被本地 Agent 调用其工具能力。提供 Windows/macOS/Linux 预编译可执行文件，亦可从源码运行；普通版支持 DirectML/Core ML 加速，CUDA 版需自行安装 CUDA 12.x + cuDNN 9.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Streamable HTTP MCP 服务，供本地 Agent 调用本地工具
- 通过 sherpa-onnx 本地运行 SenseVoice/Paraformer 语音识别
- 集成 OCR、AI 证件照、去水印、字幕修复等 AI 功能
- 提供含 CUDA_FULL 内置加速环境的预编译版本

## 适用场景

- 在桌面端一站式处理音视频转码与图片编辑
- 本地离线转录语音与识别图片文字
- 把本地工具能力通过 MCP 接入 Cursor 等 Agent 客户端
- 为视频生成并修复字幕、做多语言翻译

## 场景标签

`语音识别` `图像视频处理` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L7: # MTools
> L16: 集成图片处理、音视频编辑、AI 智能工具、开发辅助等功能，支持跨平台GPU加速
> L105: ## MCP / Agent 接入
> L107: MTools 内置 **Streamable HTTP MCP**，可在应用内开启后供 OpenClaw、Hermes、Cursor 等调用本地工具能力。

## 星数曲线

```mermaid
xychart-beta
    title "HG-ha/MTools 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1368 --> 1394
    line [1376, 1370, 1380, 1381, 1385, 1384, 1385, 1386, 1387, 1388, 1387, 1388, 1387, 1388, 1390, 1392]
```

2026-11-01 1,376 → 2026-12-04 1,392（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `b33a3ae1f026` · [字段定义](../../DATASET.md)*
