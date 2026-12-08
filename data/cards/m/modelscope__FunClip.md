# modelscope/FunClip

⭐ 6,681 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/modelscope/FunClip) · [官网](https://huggingface.co/spaces/FunAudioLLM/FunClip) · 组织维护 · 中文 README

**本地视频语音转写、字幕生成与 LLM 辅助剪辑工具**

完全开源、本地部署的视频剪辑工具：调用 FunASR Paraformer 系列模型对视频做语音识别，用户从识别结果中选择文本片段或说话人，一键剪辑对应片段并可选烧录字幕。内置 Paraformer-Large 中文 ASR、SeACo-Paraformer 热词定制、CAM++ 说话人识别；LLM 辅助剪辑为可选功能，需配置 API key，本地基础功能无需 LLM。通过 Gradio 界面交互，可本地运行也可部署服务器经浏览器访问，支持多段剪辑并输出完整与片段 SRT 字幕。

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

- 集成 Paraformer-Large ASR 与 SeACo-Paraformer 热词定制
- CAM++ 说话人识别，按说话人 ID 剪辑特定说话人片段
- 多段自由剪辑，自动输出完整视频与目标片段的 SRT 字幕
- Gradio 界面，可本地运行或部署服务器浏览器访问

## 适用场景

- 按台词文本从长视频剪出对应片段
- 按说话人身份剪辑某个发言人的内容
- 为视频自动生成并烧录中文字幕
- 指定人名、实体词作热词提升识别准确度

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L16: **FunClip** is a fully open-source, locally deployed automated video clipping tool. It leverages Alibaba TONGYI spe
> L20: - 🔥Try AI clipping using LLM in FunClip now.
> L24: - The functionalities are realized through Gradio interaction, offering simple installation and ease of use. It can

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunClip 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6495 --> 6695
    line [6511, 6535, 6541, 6544, 6549, 6551, 6562, 6567, 6571, 6577, 6592, 6605, 6616, 6622, 6625, 6636, 6645, 6648, 6650, 6652, 6654, 6665, 6668, 6670, 6671, 6679, 6679]
```

2026-11-08 6,511 → 2026-12-08 6,679（+168）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `aa9db42e0bd4` · [字段定义](../../DATASET.md)*
