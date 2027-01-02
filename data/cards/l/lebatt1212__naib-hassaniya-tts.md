# lebatt1212/naib-hassaniya-tts

⭐ 4 · Jupyter Notebook · 推送 2026-11-28 · [GitHub](https://github.com/lebatt1212/naib-hassaniya-tts) · 个人维护

**面向研究者：单块 T4 GPU 微调 Hassaniya 阿拉伯语 TTS 模型的流水线**

对 k2-fsa/OmniVoice 做LoRA 微调的端到端流水线，用于将模型适配到 Hassaniya 阿拉伯语与毛里塔尼亚演讲语音。流程包括音频自动清洗、静音修剪与 24 kHz 重采样、T4-safe fp16 LoRA 训练、Gemini 驱动的 Tashkeel（注音）文本预处理，以及 -16 LUFS 的后期母带处理。以 Colab notebook 与两个 Python 脚本形式提供，训练依赖 Google Colab T4（16GB VRAM）。数据集为 CC BY-NC 4.0，仅限非商业研究与教育用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端 Colab notebook：训练、推理与 HF 发布
- Gemini 驱动的 Hassaniya 注音与停顿优化脚本
- 音频清洗流水线：完整性检查、时长过滤、重采样
- -16 LUFS 母带处理（80Hz HPF、降噪、压缩）

## 适用场景

- 在单块 T4 GPU 上微调 Hassaniya TTS 模型
- 为低资源阿拉伯语方言构建 TTS 适配流水线
- 对生成的语音做母带级响度处理

## 场景标签

`语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L22: A **LoRA parameter-efficient fine-tune** of `k2-fsa/OmniVoice` adapted for **Hassaniya Arabic (`mey`)** and Maurita
> L33: - **Base Model:** `k2-fsa/OmniVoice` (discrete non-autoregressive diffusion language model initialized from `Qwen/Q

## 星数曲线

```mermaid
xychart-beta
    title "lebatt1212/naib-hassaniya-tts 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `65622e480d3e` · [字段定义](../../DATASET.md)*
