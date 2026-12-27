# carlosholivan/musicaiz

⭐ 194 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/carlosholivan/musicaiz) · [官网](https://carlosholivan.github.io/musicaiz) · 个人维护

**符号音乐分析与评估 Python 库：乐谱、MIDI 解析与生成评估**

读取与写出 MIDI、MusicXML、ABC 文件，提供乐段/动机/声部/和声分析、录音转谱、难度评估、模型评估（20 项指标）、多种 tokenizer（REMI/MMM/Octuple 等）与 11 个以上数据集一行加载。需要 Python 3.9+，基础依赖仅 numpy，绘图与乐谱渲染需安装 extras。AGPL v3 许可，附论文引用清单与结果复现脚本。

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

- 读取 MIDI/MusicXML/ABC 并批量处理数千个文件
- 20 项生成音乐评估指标，输出置信区间与 LaTeX 表格
- REMI、MMM、Octuple 等 9 种 tokenizer 与 MAESTRO、Lakh 等 11+ 数据集
- 提供 MCP 服务接入 Claude 类助手分析乐谱

## 适用场景

- 对符号音乐数据集做结构与和声分析
- 评估音乐生成模型输出与真实音乐的差异
- 为音乐生成模型准备 tokenizer 化的训练数据
- 在论文中对比符号音乐库的读取速度与准确率

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: A Python library to analyze, compare and prepare symbolic music: scores and MIDI files.
> L56: |The notes of a recording, with each instrument in its track|`transcribe("song.mp3", model="multi")`|audio|
> L62: |To compare generated music with real music|`evaluate("generated/", "reference/")`|the 20 metrics|

## 星数曲线

```mermaid
xychart-beta
    title "carlosholivan/musicaiz 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 193 --> 195
    line [194, 194]
```

2026-12-26 194 → 2026-12-27 194（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1b3801b350be` · [字段定义](../../DATASET.md)*
