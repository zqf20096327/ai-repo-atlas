# modelscope/FunClip

⭐ 6,748 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/modelscope/FunClip) · [官网](https://huggingface.co/spaces/FunAudioLLM/FunClip) · 组织维护 · 中文 README

**本地视频转写加字幕工具：按文本或说话人一键剪辑**

完全开源、本地部署的自动化视频剪辑工具：调用 FunASR Paraformer 系列模型对视频做语音识别，用户从识别结果中选取文本片段或说话人 ID，点击剪辑即可得到对应视频片段，并返回全片与目标片段的 SRT 字幕。内置 SeACo-Paraformer 热词定制与 CAM++ 说话人识别，通过 Gradio 界面交互，可在服务器部署后经浏览器访问；另支持接入 LLM 按提示词辅助选段剪辑。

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

- 集成 Paraformer-Large 中文 ASR，一体化预测时间戳
- SeACo-Paraformer 热词定制增强识别结果
- CAM++ 说话人识别，按说话人 ID 剪辑
- Gradio 本地服务，多段自由剪辑并输出 SRT 字幕

## 适用场景

- 从访谈或课程视频中按台词文字剪出片段
- 为视频自动生成并烧录中文字幕
- 按说话人身份剪辑特定人物的发言
- 用 LLM 辅助选取要剪的片段

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L24: **FunClip** is a fully open-source, locally deployed automated video clipping tool. It leverages Alibaba TONGYI spe
> L28: - 🔥Try AI clipping using LLM in FunClip now.
> L82: ### A. Use FunClip as local Gradio Service

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunClip 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 6643 --> 6757
    line [6652, 6654, 6665, 6668, 6670, 6671, 6679, 6681, 6686, 6692, 6694, 6697, 6702, 6710, 6711, 6715, 6720, 6724, 6729, 6731, 6733, 6735, 6736, 6739, 6748]
```

2026-12-01 6,652 → 2026-12-30 6,748（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `342c3e6569d5` · [字段定义](../../DATASET.md)*
