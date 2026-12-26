# loubbrad/aria-midi

⭐ 103 · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/loubbrad/aria-midi) · [官网](https://huggingface.co/datasets/loubb/aria-midi) · 个人维护

**118万条钢琴独奏录音转录的 MIDI 数据集**

Aria-MIDI 数据集收录 1,186,253 个 MIDI 文件，约 100,629 小时由公开钢琴独奏音频转录而来，元数据含体裁、作曲家、演奏者与作曲标识。提供 Full/Pruned/Deduped/Unique 四个子集，分别面向数据分析、基础模型预训练、生成建模与作曲指纹；预处理流程以 aria-utils 复现，数据管线组件（Aria-AMT 转录模型、Aria-CL 分类模型、Linux/CUDA 推理引擎）以 Apache-2.0 发布，数据集本体采用 CC-BY-NC-SA 4.0 许可并附论文引用信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,186,253 个 MIDI 文件、约 100,629 小时转录钢琴独奏音频
- 四个子集按去重与过滤程度区分用途
- 随附 Aria-AMT/Aria-CL 模型与 aria-utils 处理工具链
- 元数据 JSON 结构含音频质量分数

## 适用场景

- 为符号音乐生成模型预训练选取 Pruned/Deduped 子集
- 对钢琴演奏曲目做数据分析与作曲指纹研究
- 复现论文中的音频过滤与转录数据管线

## 场景标签

`数据分析` `模型训练` · 领域:效率与自动化

## 证据(README 行号)

> L5: The Aria-MIDI dataset is a collection of 1,186,253 MIDI files, comprising approximately 100,629 hours of transcribed
> L24: As detailed in our paper, Aria-MIDI was created by transcribing publicly available solo-piano audio recordings into

## 星数曲线

```mermaid
xychart-beta
    title "loubbrad/aria-midi 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-19", "2026-12-26"]
    y-axis "stars" 101 --> 104
    line [102, 103, 103]
```

2026-12-10 102 → 2026-12-26 103（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `191c7e1f7bfb` · [字段定义](../../DATASET.md)*
