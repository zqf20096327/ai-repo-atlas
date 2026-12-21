# Kuberwastaken/sweeta

⭐ 120 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Kuberwastaken/sweeta) · 个人维护

**去除 SORA 2 生成视频水印的本地工具**

针对 OpenAI SORA 2 生成视频的本地水印去除工具，使用 LaMA 图像修复模型与检测算法处理水印区域，保留（大部分）原始画质。作者声明项目目的是推动水印标识更明显，仅供教育与研究用途。提供 Windows 安装脚本、conda 环境安装流程与 Colab 笔记本，支持 GUI（PyQt6）与命令行两种运行方式，输出支持 PNG/WEBP/JPG/MP4/AVI 等格式及透明水印选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 LaMA 修复模型的水印去除，附检测灵敏度参数（--max-bbox-percent）
- GUI 与命令行两种运行模式，输出格式可指定并支持透明水印区域
- 提供 Windows 一键安装脚本、conda 环境文件与 Colab 笔记本
- 仅声明用于教育与研究目的，Apache 2.0 许可

## 适用场景

- 本地批量处理 SORA 2 生成视频的水印区域
- 通过 Colab 笔记本无需本地环境运行
- 研究水印去除对生成视频传播的影响

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L18: Sweeta is an AI-powered watermark removal tool specifically designed for SORA 2 video generations. It Uses advanced
> L88: Access the Colab notebook from here and follow the instructions.

## 星数曲线

```mermaid
xychart-beta
    title "Kuberwastaken/sweeta 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 119 --> 121
    line [120, 120]
```

2026-12-16 120 → 2026-12-21 120（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `700a4ae55a6c` · [字段定义](../../DATASET.md)*
