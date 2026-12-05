# wjluoxiao/XB_ToolBox

⭐ 491 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/wjluoxiao/XB_ToolBox) · [官网](https://space.bilibili.com/302329373) · 个人维护 · 中文 README

**ComfyUI 节点套件：为新手简化 AI 图像/视频工作流并优化 AMD GPU 显存**

一个包含 141 个节点的 ComfyUI 自定义节点套件，目标用户是刚接触 ComfyUI 的 AI 新手。功能覆盖：统一参数枢纽（图像/视频参数集中管理）、显存优化（分级清理、Block Swap、GGUF 加载器、SageAttention）、长视频分段接力（InfiniteTalk/Wan Animate/SCAIL 中继节点）、Wan 视频节点家族（内置 VAE 分块）、CosyVoice3 语音克隆、本地 LLM 提示词套件（支持本地模型与在线 API 后端）。明确面向原生 AMD GPU 生态做实验性内核优化。Wan 模型本体节点来自 ComfyUI-WanVideoWrapper，本套件不自带模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 141 个节点覆盖参数管理、显存优化、长视频接力、语音、本地 LLM 等 14 个区域
- 通过时空分块与显存卸载让消费级 GPU 运行 14B~22B 3D-DiT 视频模型
- 本地 LLM 节点同时支持本地模型与在线 API 后端，API key 存于 ComfyUI user 目录
- 针对原生 AMD GPU 生态的实验性内核优化（ROCm 别名、DirectML 分割路径）

## 适用场景

- 在消费级 AMD/其他 GPU 上降低视频生成工作流的显存占用
- 作为 ComfyUI 新手集中管理图像/视频生成参数并学习 VAE/分块概念
- 搭建数字人、长视频接力、语音克隆类 ComfyUI 工作流
- 用本地 LLM 节点增强或反向解析提示词

## 场景标签

`图像生成` `视频生成` `语音合成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: The primary goal of **XB_ToolBox** is to help AI beginners new to ComfyUI quickly master workflows, making local dep
> L76: Re-implementations of the Wan video nodes with **VAE tiling** built in (spatial + temporal chunking to flatten the 

## 星数曲线

```mermaid
xychart-beta
    title "wjluoxiao/XB_ToolBox 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 398 --> 499
    line [431, 406, 447, 450, 451, 454, 455, 460, 461, 465, 467, 469, 470, 471, 473, 475, 479, 481, 482, 483, 485, 486, 487, 488, 491]
```

2026-11-02 431 → 2026-12-05 491（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 low · 依据 README sha `216d718d03de` · [字段定义](../../DATASET.md)*
