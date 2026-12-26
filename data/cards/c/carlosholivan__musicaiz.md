# carlosholivan/musicaiz

⭐ 194 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/carlosholivan/musicaiz) · [官网](https://carlosholivan.github.io/musicaiz) · 个人维护

**为音乐研究者提供符号音乐生成、评估与分析的 Python 库**

musicaiz 是一个 Python 库，支持加载与保存 MIDI、MusicXML、ABC 格式，执行乐段分割、和声分析、声部与旋律提取、录音对齐，并提供 20 项指标的生成音乐评估协议（mz-1）。内置基于 numpy 神经网络与 Viterbi 的和声分析模型、卷积网络节拍检测等模型，另支持 REMI/MMM/CPWord/Octuple 等 tokenizer 及与 symusic、muspy、pretty_midi、music21、miditok 的互转。仅需 numpy 依赖，按 extras 安装可选功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载/保存 MIDI、MusicXML、ABC，并行处理每秒数百个文件
- 乐段/乐句/动机分割与调性、罗马数字、终止式分析
- 20 项指标的生成音乐评估，输出置信区间与 LaTeX 表格
- 支持 REMI、MMM、CPWord、Octuple 等 tokenizer 及 5 库互转

## 适用场景

- 训练音乐生成模型后用它评估生成结果与真实音乐的差异
- 批量读取 MAESTRO、Lakh 等数据集并做结构分析
- 将 MIDI 演奏对齐到真实小节并导出乐谱

## 场景标签

`科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: A Python library for symbolic music generation, analysis and visualization.
> L28: |**Analyze**|key, local keys, Roman numerals and cadences|16 Beethoven movements and 245 from Corelli to Bartók, se
> L35: |**Evaluate**|generated music against a reference, with a table for the paper|20 metrics, each one measured with ni


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `52fe89c4365d` · [字段定义](../../DATASET.md)*
