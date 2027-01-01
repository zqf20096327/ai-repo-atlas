# modelscope/FunClip

⭐ 6,753 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/modelscope/FunClip) · [官网](https://huggingface.co/spaces/FunAudioLLM/FunClip) · 组织维护 · 中文 README

**本地视频转写与字幕、LLM 辅助剪辑工具**

全本地部署的自动化视频剪辑工具：用 FunASR Paraformer 系列模型对视频做语音识别并生成带时间戳的转写与 SRT 字幕，用户从识别结果中选取文本片段或说话人 ID，点击即可裁出对应视频片段并烧录字幕。集成 SeACo-Paraformer 热词定制与 CAM++ 说话人识别；可选接入 GPT/Moonshot 等 LLM 按语义选取片段。通过 Gradio 提供本地 Web 界面，也可部署在服务器经浏览器访问；模型权重需另行下载，未包含在安装包中。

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

- Paraformer-Large 中文语音识别与集成时间戳预测
- SeACo-Paraformer 热词定制提升实体词识别
- CAM++ 说话人识别，可按说话人 ID 剪辑
- 多段自由剪辑，自动输出整段与目标片段 SRT 字幕

## 适用场景

- 从长视频中按台词文本剪出片段并烧录中文字幕
- 按说话人 ID 剪出特定发言人的片段
- 为已含字幕的视频按 SRT 编号一键剪辑
- 接入 LLM 按语义自动选取要剪辑的片段

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L24: **FunClip** is a fully open-source, locally deployed automated video clipping tool. It leverages Alibaba TONGYI spe
> L28: - 🔥Try AI clipping using LLM in FunClip now.
> L32: - The functionalities are realized through Gradio interaction, offering simple installation and ease of use. It can

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunClip 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6657 --> 6761
    line [6665, 6668, 6670, 6671, 6679, 6681, 6686, 6692, 6694, 6697, 6702, 6710, 6711, 6715, 6720, 6724, 6729, 6731, 6733, 6735, 6736, 6739, 6748, 6749, 6753]
```

2026-12-03 6,665 → 2027-01-01 6,753（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `74b3194573f4` · [字段定义](../../DATASET.md)*
