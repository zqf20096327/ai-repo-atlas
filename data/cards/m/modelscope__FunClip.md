# modelscope/FunClip

⭐ 6,749 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/modelscope/FunClip) · [官网](https://huggingface.co/spaces/FunAudioLLM/FunClip) · 组织维护 · 中文 README

**给视频创作者做语音识别转写并生成字幕与片段剪辑**

FunClip 是全本地部署的自动化视频剪辑工具：用 FunASR Paraformer 系列模型对视频做语音识别，用户从识别结果中选择文本段或说话人，点击按钮得到对应视频片段，并自动输出全片与目标段的 SRT 字幕。集成 SeACo-Paraformer 热词定制与 CAM++ 说话人识别，通过 Gradio 交互运行，可服务器部署经浏览器访问；LLM 辅助剪辑为可选路径，需另行配置 API key。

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

- 集成 Paraformer-Large 中文 ASR 与集成式时间戳预测
- SeACo-Paraformer 热词定制提升实体词识别
- CAM++ 说话人识别支持按说话人 ID 剪辑
- Gradio 本地界面，输出全片与片段 SRT 字幕

## 适用场景

- 从长视频里按口播文本挑出片段并烧录字幕
- 按说话人 ID 剪出特定人物的发言段落
- 已有 SRT 字幕时按字幕序号直接切割视频
- 对视频做离线语音转写生成字幕文件

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L24: **FunClip** is a fully open-source, locally deployed automated video clipping tool. It leverages Alibaba TONGYI spe
> L28: - 🔥Try AI clipping using LLM in FunClip now.

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunClip 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6645 --> 6758
    line [6654, 6665, 6668, 6670, 6671, 6679, 6681, 6686, 6692, 6694, 6697, 6702, 6710, 6711, 6715, 6720, 6724, 6729, 6731, 6733, 6735, 6736, 6739, 6748, 6749]
```

2026-12-02 6,654 → 2026-12-31 6,749（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f2e94e6ad9e5` · [字段定义](../../DATASET.md)*
