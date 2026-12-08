# MakeBlackSheepGreat/xiaomi-OCR0-adreno-android

⭐ 3 · Python · NOASSERTION · 推送 2026-10-31 · [GitHub](https://github.com/MakeBlackSheepGreat/xiaomi-OCR0-adreno-android) · 个人维护 · 中文 README

**骁龙手机上用开源 GPU 驱动本地跑 Xiaomi-OCR-0**

一套在 Android 手机（骁龙 8 Elite Gen 5）上本地部署 Xiaomi-OCR-0（0.8B OCR 专用 VLM）的工程方案：Q4_K_M 量化模型、自编 Mesa Turnip（kgsl 后端）驱动 Adreno GPU、推理走 llama.cpp，并通过 DSH 的 MCP 暴露图片/PDF 转 Markdown、关键字段抽取与 VQA 四个工具。README 给出实测基准、显存/内存上限、排错表与 OCRAench 复现脚本；限制包括 NPU 不可用、版面切分不可用、上下文需 ≤4096。面向希望在手机端复现本地 OCR 推理的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自编 Mesa Turnip（-Dfreedreno-kmds=kgsl）使 Adreno 840 经 Vulkan 可用
- Q4_K_M 量化模型 518 MB，GPU 生成速度 29–34 tok/s（CPU 3.7–6.5 tok/s）
- MCP 集成提供 ocr_image / ocr_pdf / kie_image / vqa_image 四个工具
- OCRBench 1000 题评测 78.30% 并提供复现与计分脚本

## 适用场景

- 在没有 root 和厂商 SDK 的 Android 手机上本地跑 OCR 模型
- 通过 MCP 把手机端 OCR 接入本地 AI 助手工作流
- 复现 Adreno GPU 上 VLM 量化推理的性能评测

## 场景标签

`OCR` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L3: 在 Android 手机上用**开源驱动**把 Xiaomi-OCR-0（0.8B OCR 专用 VLM）完整跑起来：Q4_K_M 量化 + Mesa Turnip（kgsl 后端）走 Adreno GPU + llama.cpp，
> L5: 无需 root、无需厂商 SDK、无需 NPU。纯 proot 环境内实测可用。
> L96: 推理服务启动后，通过 `dsh-mcp-client` 暴露四个工具：

## 星数曲线

```mermaid
xychart-beta
    title "MakeBlackSheepGreat/xiaomi-OCR0-adreno-android 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7fda76b38e6b` · [字段定义](../../DATASET.md)*
