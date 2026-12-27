# modelscope/FunClip

⭐ 6,736 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/modelscope/FunClip) · [官网](https://huggingface.co/spaces/FunAudioLLM/FunClip) · 组织维护 · 中文 README

**本地视频剪辑工具：语音识别、字幕生成与 LLM 辅助切片**

FunClip 是完全开源、本地部署的自动视频剪辑工具。它使用阿里通义实验室开源的 FunASR Paraformer 系列模型对视频做语音识别，用户从识别结果中选取文本片段或说话人，点击按钮即可得到对应视频切片，并自动输出完整视频与目标片段的 SRT 字幕。集成 SeACo-Paraformer 热词定制与 CAM++ 说话人识别，支持按说话人剪辑；通过 Gradio 提供本地 Web 界面，也可部署在服务器经浏览器访问。LLM 辅助剪辑需另配 API key，本地剪辑路径无需密钥。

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

- 基于 FunASR Paraformer 的语音识别与时间戳预测
- SeACo-Paraformer 热词定制与 CAM++ 说话人识别剪辑
- 多段自由剪辑并输出全片与片段 SRT 字幕
- 可选 LLM 辅助剪辑，支持多种 OpenAI 兼容网关

## 适用场景

- 从长视频中按台词文本快速剪出目标片段
- 按说话人 ID 剪出特定人物的发言段落
- 为视频自动生成并烧录中文字幕
- 用 LLM 从识别结果中挑选要点自动切片

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L20: **FunClip** is a fully open-source, locally deployed automated video clipping tool. It leverages Alibaba TONGYI spe
> L24: - 🔥Try AI clipping using LLM in FunClip now.
> L83: 1. Choose your video in **Video Input**. A preview means the file is loaded, not transcribed. Click **ASR** and wai

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunClip 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 6640 --> 6744
    line [6648, 6650, 6652, 6654, 6665, 6668, 6670, 6671, 6679, 6681, 6686, 6692, 6694, 6697, 6702, 6710, 6711, 6715, 6720, 6724, 6729, 6731, 6733, 6735, 6736]
```

2026-11-28 6,648 → 2026-12-27 6,736（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `8e097ef40a13` · [字段定义](../../DATASET.md)*
