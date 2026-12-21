# modelscope/FunClip

⭐ 6,720 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/modelscope/FunClip) · [官网](https://huggingface.co/spaces/FunAudioLLM/FunClip) · 组织维护 · 中文 README

**本地部署的视频转写、字幕生成与 LLM 辅助剪辑工具**

FunClip 是本地部署的开源视频剪辑工具：调用 FunASR Paraformer 系列模型对视频做语音识别并生成整段与目标片段的 SRT 字幕，用户从识别结果中选取文本片段或说话人 ID 后一键剪辑，可烧录字幕。支持 SeACo-Paraformer 热词定制与 CAM++ 说话人识别，通过 Gradio 界面交互，可部署在服务器经浏览器访问；LLM 辅助剪辑需另行配置 API key，本地使用无密钥也可运行。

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

- 集成 Paraformer-Large 中文 ASR，集成式预测时间戳
- SeACo-Paraformer 热词定制与 CAM++ 说话人识别剪辑
- 多段自由剪辑并输出整段与片段 SRT 字幕
- Gradio 本地界面，支持多模型选择（sensevoice/fun-asr-nano/MOSS）

## 适用场景

- 从长视频中按台词或说话人剪出片段并烧录字幕
- 给视频生成 SRT 字幕
- 指定人名等热词提高识别准确度后剪辑
- 接入 LLM 网关按语义自动选取剪辑段

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L16: **FunClip** is a fully open-source, locally deployed automated video clipping tool. It leverages Alibaba TONGYI spe
> L20: - 🔥Try AI clipping using LLM in FunClip now.

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunClip 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 6606 --> 6730
    line [6616, 6622, 6625, 6636, 6645, 6648, 6650, 6652, 6654, 6665, 6668, 6670, 6671, 6679, 6681, 6686, 6692, 6694, 6697, 6702, 6710, 6711, 6715, 6720]
```

2026-11-22 6,616 → 2026-12-21 6,720（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `282a97aff914` · [字段定义](../../DATASET.md)*
