# lhotse-speech/lhotse

⭐ 1,165 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/lhotse-speech/lhotse) · [官网](https://lhotse.readthedocs.io/en/latest/) · 组织维护

**为多模态 ML 项目准备数据集与构建 PyTorch 数据管线的库**

Lhotse 是一个 Python 库，用于准备多模态（音频、视频、图像、文本）数据集并构建可扩展的 PyTorch 数据管线。核心机制包括：以 JSONL 清单描述录音与标注（RecordingSet/SupervisionSet/CutSet）、懒加载流式处理大清单、在线截断/填充/混合/增强、按时长动态分桶批处理、分片存储格式 Lhotse Shar，以及可索引、可断点续跑的 dataloader。提供标准语料集的 prepare recipes 与示例教程 notebook。安装依赖 PyTorch；音频后端 torchaudio/TorchCodec 可选，TorchCodec 需 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态清单系统：RecordingSet/SupervisionSet/CutSet 描述录音、标注与训练样例
- 懒加载流式处理与按时长动态分桶批处理，避免全量载入内存
- Lhotse Shar 分片存储支持本地/远程模块化顺序 I/O，可索引可断点续跑
- 提供常用语料集 prepare recipes 与 Colab 教程

## 适用场景

- 为语音识别训练准备带转写与说话人标注的音频数据集
- 构建分布式训练中不重叠、可断点续跑的数据加载管线
- 将 Kaldi 数据导入导出并与 PyTorch 训练流程衔接

## 场景标签

 · 领域:机器学习/语音数据处理

## 证据(README 行号)

> L15: Lhotse is a Python library for preparing multimodal datasets and building scalable
> L16: PyTorch data pipelines. It provides manifests for audio, video, images, and text,
> L117: - Icefall: speech recognition recipes combining

## 星数曲线

```mermaid
xychart-beta
    title "lhotse-speech/lhotse 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04"]
    y-axis "stars" 1159 --> 1168
    line [1161, 1160, 1161, 1162, 1164, 1166, 1167, 1166, 1167, 1166, 1165, 1165]
```

2026-11-01 1,161 → 2026-12-04 1,165（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `87eed522b13d` · [字段定义](../../DATASET.md)*
