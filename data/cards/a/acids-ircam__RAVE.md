# acids-ircam/RAVE

⭐ 1,842 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/acids-ircam/RAVE) · 组织维护

**给音乐人与开发者训练实时神经音频合成/变分自编码器模型**

RAVE（Realtime Audio Variational autoEncoder）的官方实现，提供命令行工具覆盖数据预处理、训练、微调、导出全流程：音频预处理支持重采样、分块、元数据解析与数据增强；提供 v1–v4、discrete、raspberry 等十余种架构配置并给出各配置的最低 GPU 显存；训练后可导出 torchscript 流式模型，供 nn~、RAVE VST 或 Max 中实时使用。需 Python ≥ 3.11，pip 安装，官方提供 Colab 训练笔记本与 Discord 社区。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令行覆盖 preprocess/train/finetune/export/generate 全流程
- 十余种架构配置（v1–v4、discrete、causal、raspberry 等）
- 导出流式 torchscript 模型，支持 nn~、VST 与 Max 实时运行
- 提供 Colab 训练与微调笔记本，检查点保存在 Google Drive

## 适用场景

- 在自建音频数据上训练神经合成模型用于演出或装置
- 对已有模型做微调实现音色转换（如 flute 到 voice）
- 在 Max 8 或 DAW 中加载导出模型做实时音频处理
- 在 Raspberry Pi 4 上运行轻量配置的实时推理

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: # RAVE: Realtime Audio Variational autoEncoder
> L67: Training a RAVE model usually involves 3 separate steps, namely _dataset preparation_, _training_ and _export_. All

## 星数曲线

```mermaid
xychart-beta
    title "acids-ircam/RAVE 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1815 --> 1845
    line [1817, 1826, 1829, 1830, 1831, 1832, 1834, 1833, 1834, 1835, 1836, 1837, 1838, 1839, 1841, 1842, 1843, 1842]
```

2026-11-07 1,817 → 2026-12-07 1,842（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `edc323fe1733` · [字段定义](../../DATASET.md)*
