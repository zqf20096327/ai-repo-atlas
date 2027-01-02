# rookiestar28/ComfyUI-TranslateGemma

⭐ 34 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/rookiestar28/ComfyUI-TranslateGemma) · 个人维护

**接入 Google TranslateGemma 的 ComfyUI 翻译节点（55 种语言+图片翻译）**

为 ComfyUI 提供 TranslateGemma（基于 Gemma 3 的翻译模型家族）节点：支持 55 种语言文本互译、图片内文字的翻译（含逐帧处理的图片批次）、4B/12B/27B 三档模型规模。首跑经 Hugging Face 自动下载门控模型，也支持手动离线下载放置到 ComfyUI 的 LLM 模型根目录；可选 BitsAndBytes 量化、OpenCC 简繁转换模式（无需加载模型）、长文本分段/auto-continue 策略与下载失败诊断。需在 ComfyUI 的 Python 环境中安装，模型使用需先在 Hugging Face 接受 Gemma 许可条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 种语言文本翻译与图片文字翻译（支持图片批次逐帧处理）
- 4B/12B/27B 模型规模可选，支持 BitsAndBytes 4/8bit 量化（可选安装）
- 支持 ComfyUI 共享 LLM 模型根目录与手动离线下载
- OpenCC 简繁转换模式无需加载模型

## 适用场景

- 在 ComfyUI 工作流中对文本或图片中的文字做翻译
- 网络受限环境下离线使用 TranslateGemma 模型
- 工作流中对图片批次逐帧提取并翻译文字

## 场景标签

 · 领域:翻译/ComfyUI 插件

## 证据(README 行号)

> L3: A ComfyUI integration for TranslateGemma — Google's open source translation model family built on Gemma 3. It suppor
> L88: ## Installation
> L243: Category: `text/translation`

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI-TranslateGemma 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-03 34 → 2027-01-02 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `33bfc46940b4` · [字段定义](../../DATASET.md)*
