# robertolupi/deep-cuts

⭐ 10 · Rust · AGPL-3.0 · 推送 2026-06-19 · [GitHub](https://github.com/robertolupi/deep-cuts) · [官网](https://robertolupi.github.io/deep-cuts/) · 个人维护

**给制作人离线分析本地曲库的音频智能桌面应用**

面向音乐制作人的本地优先桌面应用：对本地曲库执行 DSP 与离线机器学习分析，输出 BPM、调性、响度、波形、流派（Essentia ONNX 400 类）、人声检测、七维情绪、CLAP 音频嵌入与 Qwen2-Audio 生成的文字描述。提供侧栏过滤、CLAP KNN 相似曲目、UMAP 音乐地图、与音轨对话的本地多模态聊天、播放列表与统计页。macOS 提供 Apple Silicon 安装包；未下载 AI 模型时核心 DSP 分析仍可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Essentia Discogs-Effnet ONNX 分类器输出 400 类流派、人声检测与七维情绪
- LAION CLAP 嵌入存入 sqlite-vec，支持 KNN 相似曲目与 UMAP 音乐地图
- 本地 Qwen2-Audio-7B（经 llama-server）生成音轨描述并支持与音轨对话
- 100% 离线运行，macOS 沙盒设计，可选 JSON sidecar 持久化分析结果

## 适用场景

- 按 BPM、调性、情绪、人声等声学特征筛选和检索参考曲目
- 点击某首曲目找出全曲库中最相似的音轨
- 与 AI 对话询问某段音频的编曲或混音问题
- 在音乐地图上浏览整座曲库的声学分布

## 场景标签

 · 领域:音乐/音频工具

## 证据(README 行号)

> L3: Deep Cuts is an offline-first studio audio analysis application and reference library. It cuts through thousands of 
> L35: - **Essentia Classifier** — Discogs-Effnet ONNX model for hierarchical genre (400 classes), vocal/instrumental dete
> L37: - **Qwen2-Audio Description** — local Qwen2-Audio-7B-Instruct GGML model (served via `llama-server`) produces a fre

## 星数曲线

```mermaid
xychart-beta
    title "robertolupi/deep-cuts 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1d817b0c90ec` · [字段定义](../../DATASET.md)*
