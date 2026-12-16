# modelscope/FunClip

⭐ 6,702 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/modelscope/FunClip) · [官网](https://huggingface.co/spaces/FunAudioLLM/FunClip) · 组织维护 · 中文 README

**本地部署的视频转录、字幕生成与 LLM 辅助剪辑工具**

基于 FunASR Paraformer 系列模型对视频做语音识别，用户从识别结果中选取文本片段或说话人 ID，一键得到对应视频片段及完整/目标段 SRT 字幕，可烧录中文字幕（内置 Pillow 渲染与 Noto CJK 字体）。集成 SeACo-Paraformer 热词定制与 CAM++ 说话人识别，LLM 辅助剪辑可选接入 OpenAI 兼容网关，本地 Gradio 运行无需 LLM key。通过 git clone 源码或 release 源码包安装，模型权重需首次运行时下载。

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

- Paraformer-Large 中文 ASR，集成式时间戳预测
- SeACo-Paraformer 热词定制与 CAM++ 说话人识别剪辑
- 多段自由剪辑，自动输出完整与目标段 SRT 字幕
- 可选 MOSS-Transcribe-Diarize 长音频转录路径（经本地 vLLM 服务）

## 适用场景

- 从长视频中按台词文本快速截取片段并加字幕
- 按说话人身份剪辑特定发言者的段落
- 中文视频内容创作者的本地字幕制作

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L16: **FunClip** is a fully open-source, locally deployed automated video clipping tool. It leverages Alibaba TONGYI spe
> L20: - 🔥Try AI clipping using LLM in FunClip now.
> L24: - The functionalities are realized through Gradio interaction, offering simple installation and ease of use. It can

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunClip 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 6554 --> 6715
    line [6567, 6571, 6577, 6592, 6605, 6616, 6622, 6625, 6636, 6645, 6648, 6650, 6652, 6654, 6665, 6668, 6670, 6671, 6679, 6681, 6686, 6692, 6694, 6697, 6702, 6702]
```

2026-11-17 6,567 → 2026-12-16 6,702（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `69da2cd30346` · [字段定义](../../DATASET.md)*
