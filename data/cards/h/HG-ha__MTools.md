# HG-ha/MTools

⭐ 1,394 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/HG-ha/MTools) · 个人维护 · 中文 README

**桌面多功能工具集：音视频/图片/文本处理并内置 AI 功能与本地 MCP 服务**

基于 Python 与 Flet 构建的跨平台桌面工具集，集成图片处理、音视频编辑、文本操作、开发辅助等功能。AI 部分包括本地语音识别（经 sherpa-onnx 集成 SenseVoice/Paraformer）、OCR、AI 证件照、去水印、字幕修复与 AI 翻译（经 OpenAI 兼容 API），并提供内置 Streamable HTTP MCP 服务，供 Agent 客户端调用本地工具。提供 Windows/macOS/Linux 预编译可执行文件，也可从源码运行；GPU 加速依赖 ONNX Runtime（DirectML/CUDA/Core ML）。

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

- 集成音视频、图片、文本、编码等多类工具的桌面应用
- 本地语音识别：sherpa-onnx 集成 SenseVoice/Paraformer，无需 funasr Python 包
- 内置 Streamable HTTP MCP 服务，供 OpenClaw/Hermes/Cursor 等调用
- 提供普通/DirectML/CUDA/CUDA_FULL 多种预编译版本，支持 GPU 加速

## 适用场景

- 本地离线语音转文字与 OCR 识别
- 字幕修复与 AI 翻译等音视频处理
- 通过 MCP 让本地 Agent 调用桌面工具能力
- 制作 AI 证件照、去除视频水印

## 场景标签

`语音识别` `OCR` `图像视频处理` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: # MTools
> L109: ## MCP / Agent 接入
> L118: 语音识别已通过 **sherpa-onnx** 集成 SenseVoice / Paraformer（完全本地，无需 `funasr` Python 包）。

## 星数曲线

```mermaid
xychart-beta
    title "HG-ha/MTools 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1368 --> 1396
    line [1370, 1380, 1381, 1385, 1384, 1385, 1386, 1387, 1388, 1387, 1388, 1387, 1388, 1390, 1392, 1394, 1394]
```

2026-11-07 1,370 → 2026-12-07 1,394（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e11f6a1099d4` · [字段定义](../../DATASET.md)*
