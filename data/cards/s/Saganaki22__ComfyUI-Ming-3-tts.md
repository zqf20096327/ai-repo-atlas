# Saganaki22/ComfyUI-Ming-3-tts

⭐ 37 · Python · MIT · 推送 2026-10-31 · [GitHub](https://github.com/Saganaki22/ComfyUI-Ming-3-tts) · [官网](https://huggingface.co/drbaph/Ming-3.0-tts-ComfyUI) · 个人维护 · 中文 README

**Ming-3.0-tts 的 ComfyUI 原生节点：文本转语音与声音克隆**

将 Ming-3.0-tts 移植为 ComfyUI 自定义节点，提供 0.5B 与 Tiny 9B 两个模型规模，支持克隆、音色设计、内置音色、情感、方言、播客多说话人等 8 类任务。通过 Load Model / Generate 等节点接入 ComfyUI 工作流，输出 44.1 kHz 单声道音频；克隆支持 7 种语言，可配本地 Whisper 自动转录参考音频。提供 INT8 量化权重与共享模型路径配置；支持 CUDA 与 CPU 运行，Tiny 的 FLA 内核为可选加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 类生成任务：克隆、音色设计、内置音色、自由指令、基础属性、情感、方言、播客
- 支持 0.5B 与 Tiny 9B，含 INT8 ConvRot 量化权重
- 内置 Whisper 转录节点实现参考音频自动转写
- 克隆覆盖中、英、德、西、法、韩、日 7 种语言

## 适用场景

- 在 ComfyUI 工作流中用参考录音克隆声音生成新语音
- 用 Tiny 9B 生成多说话人播客对话
- 生成带 [Laughter]/[Sigh] 等 vocal tag 的语音
- 生成粤语、四川话等方言语音

## 场景标签

`语音合成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L7: Native ComfyUI port of Ming-3.0-tts, supporting 0.5B and Tiny 9B speech generation.
> L18: 3. Restart ComfyUI, then add **Ming TTS Load Model**, **Ming TTS Generate** and an existing **Preview Audio** or **

## 星数曲线

```mermaid
xychart-beta
    title "Saganaki22/ComfyUI-Ming-3-tts 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-08"]
    y-axis "stars" 27 --> 38
    line [28, 31, 32, 33, 34, 35, 37, 37]
```

2026-11-08 28 → 2026-12-08 37（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `eabaa48d20d7` · [字段定义](../../DATASET.md)*
