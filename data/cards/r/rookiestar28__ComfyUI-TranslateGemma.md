# rookiestar28/ComfyUI-TranslateGemma

⭐ 34 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/rookiestar28/ComfyUI-TranslateGemma) · 个人维护 · 中文 README

**ComfyUI 翻译节点：接入 TranslateGemma 做文本与图片翻译**

为 ComfyUI 提供的 TranslateGemma 自定义节点，基于 Google 的 Gemma 3 翻译模型家族，覆盖 55 种语言的文本翻译，支持 4B/12B/27B 三种模型规格，并可读取图片中的文字进行多模态翻译。通过 Hugging Face 首次运行自动下载模型（需接受 Gemma 许可），模型存放于 ComfyUI 的 LLM 模型根目录，支持共享模型根复用快照与可续传下载。另提供 OpenCC 简繁转换模式，无需加载模型；量化（BitsAndBytes）为独立可选安装路径。需 Python 3.12–3.14、Transformers >=4.57，PyTorch 使用宿主 ComfyUI 自带构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 55 种语言文本翻译与图片内文字的多模态翻译
- 4B/12B/27B 三档模型规格可选
- Hugging Face 门控模型自动下载、断点续传与手动离线安装
- OpenCC 简繁转换模式，无需加载模型

## 适用场景

- 在 ComfyUI 工作流中串联节点做批量文本翻译
- 翻译图片中出现的文字（OCR 式多模态翻译）
- 仅做简体↔繁体转换而不加载模型

## 场景标签

 · 领域:翻译/ComfyUI 生态

## 证据(README 行号)

> L3: A ComfyUI integration for TranslateGemma — Google's open source translation model family built on Gemma 3. It suppor
> L54: - Text translation across 55 languages
> L58: - Optional image input: translate text found in images (multimodal)

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI-TranslateGemma 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-26", "2026-11-27", "2026-12-08"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-08 32 → 2026-12-08 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `160baddbc525` · [字段定义](../../DATASET.md)*
