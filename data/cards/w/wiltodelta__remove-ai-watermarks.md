# wiltodelta/remove-ai-watermarks

⭐ 6,828 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**检测并移除图像/视频/音频/文本中 AI 水印与溯源元数据的工具**

提供 Python 库、CLI 与 agent skill 三种形态，用于检查内容来源并移除 AI 水印：读取/剥离 C2PA、EXIF、TC260 AIGC 等溯源元数据（identify/metadata 命令），移除已注册的可见 AI 标记（Gemini、Sora、Veo、Seedance、豆包等），并支持可选的音频水印检测（AudioSeal/WavMark 等方案）与基于扩散再生成的隐形水印干扰（需 CUDA）。支持目录批量处理、选择性 GOP 流拷贝；无本地 SynthID 像素检测器。作者声明为研究项目，限用于自有内容，并提示部分司法辖区限制去除 AI 标签。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- identify/metadata 命令读取 AI 溯源元数据且不修改原文件
- 支持图像、视频、音频、文本四类媒体的元数据剥离与可见标记移除
- 隐形水印移除通过扩散再生成实现，需 NVIDIA GPU CUDA
- 提供 agent skill 与 MCP server 形态，附带托管 REST API（另行申请）

## 适用场景

- 检查自己生成内容的来源标签与 C2PA 元数据
- 批量剥离导出图像/视频中的 AIGC 元数据
- 移除生成图像上可见的平台 AI 标记

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Check provenance and remove AI watermarks from images, video, audio, and text you generated or edited.
> L73: > This is a research project on AI provenance signals, for lawful use on content
> L106: |Regenerate an image to disrupt invisible watermarks|`invisible`|Required (CUDA)|

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6449 --> 6862
    line [6483, 6490, 6520, 6540, 6558, 6570, 6584, 6601, 6618, 6633, 6650, 6655, 6665, 6671, 6696, 6713, 6725, 6753, 6765, 6777, 6780, 6786, 6793, 6800, 6805, 6814, 6828]
```

2026-11-24 6,483 → 2026-12-23 6,828（+345）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `6b01244e366f` · [字段定义](../../DATASET.md)*
