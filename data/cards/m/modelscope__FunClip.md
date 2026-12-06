# modelscope/FunClip

⭐ 6,671 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/modelscope/FunClip) · [官网](https://huggingface.co/spaces/FunAudioLLM/FunClip) · 组织维护 · 中文 README

**本地视频转写与字幕烧录剪辑工具，支持 LLM 选段**

FunClip 是全开源、本地部署的自动化视频剪辑工具：先用 FunASR Paraformer 系列模型对视频做语音识别，用户从识别结果中选取文本片段或说话人 ID，点击裁剪得到对应视频片段，可同时输出完整视频与目标片段的 SRT 字幕并将字幕烧录进视频。集成 SeACo-Paraformer 热词定制与 CAM++ 说话人识别；可选接入 LLM 网关或 TwelveLabs Pegasus 做基于内容的选段。通过 Gradio 界面运行，也可部署到服务器经浏览器访问；另提供 Modelscope 与 HuggingFace Space 在线体验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 FunASR Paraformer 的语音识别与时间戳预测，支持中文与英文模型
- SeACo-Paraformer 热词定制提升实体词识别
- CAM++ 说话人识别，可按说话人 ID 裁剪片段
- 可选 LLM 网关（OrcaRouter/Cheaper Inference）与 TwelveLabs Pegasus 辅助选段

## 适用场景

- 从长视频中按台词文本快速剪出片段并烧录字幕
- 按说话人裁剪特定人物的发言片段
- 用热词定制提升含专有名词视频的识别质量
- 想尝试 LLM 根据转写内容自动选取高光片段

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L16: **FunClip** is a fully open-source, locally deployed automated video clipping tool. It leverages Alibaba TONGYI spe
> L21: - FunClip integrates Alibaba's open-source industrial-grade model Paraformer-Large, which is one of the best-perfor
> L115: Besides the transcript-based LLMs above, FunClip can route LLM-assisted clipping through OrcaRouter, an OpenAI-com

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunClip 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 6426 --> 6693
    line [6448, 6511, 6535, 6541, 6544, 6549, 6551, 6562, 6567, 6571, 6577, 6592, 6605, 6616, 6622, 6625, 6636, 6645, 6648, 6650, 6652, 6654, 6665, 6668, 6670, 6671]
```

2026-11-06 6,448 → 2026-12-06 6,671（+223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `212c64986c0e` · [字段定义](../../DATASET.md)*
