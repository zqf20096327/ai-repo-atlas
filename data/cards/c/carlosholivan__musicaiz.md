# carlosholivan/musicaiz

⭐ 194 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/carlosholivan/musicaiz) · [官网](https://carlosholivan.github.io/musicaiz) · 组织维护

**符号音乐分析评估库：解析乐谱与 MIDI 并量化评估生成模型**

musicaiz 是一个 Python 库，读取与写入 MIDI、MusicXML、MEI、Humdrum、ABC 格式，提供乐句/动机/声部/和声/调性分析、演奏对齐与难度评估等功能，每个模块附带验证指标与失败场景说明。内置 20 个生成音乐评估指标与基准测试，支持 REMI、MMM、Octuple 等 tokenizer 训练，一键加载 MAESTRO、Lakh、POP909 等数据集，并可转换到 symusic、pretty_midi、music21 等库。安装需 Python 3.9+，基础依赖仅 numpy。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 MIDI/MusicXML/MEI/Humdrum/ABC 多格式读写与批量加载
- 提供乐句、赋格、和声、声部、难度等分析功能并公开验证结果
- 20 个生成音乐评估指标，输出含置信区间的报告
- 内置 MAESTRO、Lakh、POP909 等 11+ 数据集一键加载

## 适用场景

- 分析乐谱结构、和声与声部并量化难度
- 用 20 个指标对比模型生成音乐与真实音乐
- 为音乐生成模型训练 tokenizer 与加载数据集
- 在 MIDI/MusicXML/ABC 等格式间批量转换

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: A Python library to analyze, compare and prepare symbolic music: scores and MIDI files.
> L56: |The notes of a recording, from a file or a direct link, with each instrument in its track|`transcribe("song.mp3", 
> L58: |Tokens for a model: REMI, MMM, Octuple, BEAT and 4 more. Train a vocabulary with your music|`score.tokenize("remi"

## 星数曲线

```mermaid
xychart-beta
    title "carlosholivan/musicaiz 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 193 --> 195
    line [194, 194]
```

2026-12-26 194 → 2026-12-31 194（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e535a297b713` · [字段定义](../../DATASET.md)*
