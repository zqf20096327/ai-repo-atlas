# modelscope/FunClip

⭐ 6,733 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/modelscope/FunClip) · [官网](https://huggingface.co/spaces/FunAudioLLM/FunClip) · 组织维护 · 中文 README

**本地部署的语音识别视频剪辑工具：选文本或说话人即可出片段**

FunClip 是完全开源、本地部署的自动化视频剪辑工具：先用阿里通义实验室开源的 FunASR Paraformer 系列模型对视频做语音识别并生成 SRT 字幕，用户从识别结果中选取文本片段或说话人 ID，点击剪辑即得到对应视频片段，可将字幕烧录进视频。集成 SeACo-Paraformer 热词定制与 CAM++ 说话人识别，通过 Gradio 提供本地 Web 界面，可部署在服务器经浏览器访问；另支持接入 LLM 按 prompt 辅助剪辑，需自备 API key。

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

- 基于 Paraformer-Large 的中文语音识别与集成时间戳预测
- SeACo-Paraformer 热词定制增强识别结果
- CAM++ 说话人识别，可按说话人 ID 剪辑
- LLM 辅助剪辑，支持多个 OpenAI 兼容网关

## 适用场景

- 从访谈或口播视频中按台词文本截取片段
- 按说话人 ID 剪出某位发言者的所有片段
- 给剪辑片段自动烧录中文字幕
- 用 LLM 按 prompt 自动挑选要剪的段落

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L20: **FunClip** is a fully open-source, locally deployed automated video clipping tool. It leverages Alibaba TONGYI spe
> L24: - 🔥Try AI clipping using LLM in FunClip now.
> L28: - The functionalities are realized through Gradio interaction, offering simple installation and ease of use. It can

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunClip 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6615 --> 6741
    line [6625, 6636, 6645, 6648, 6650, 6652, 6654, 6665, 6668, 6670, 6671, 6679, 6681, 6686, 6692, 6694, 6697, 6702, 6710, 6711, 6715, 6720, 6724, 6729, 6731]
```

2026-11-25 6,625 → 2026-12-24 6,731（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `fcf40256c480` · [字段定义](../../DATASET.md)*
