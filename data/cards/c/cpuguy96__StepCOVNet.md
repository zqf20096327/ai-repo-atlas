# cpuguy96/StepCOVNet

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/cpuguy96/StepCOVNet) · [官网](https://stepcov.net) · 个人维护

**从任意音频生成 StepMania/ITGmania 多难度舞谱**

基于 PyTorch 的两阶段模型：第一阶段做节拍对齐的自监督音频步点放置，第二阶段用对称感知自回归模型选择箭头方向，输出含 Beginner–Challenge 五档难度的完整 StepMania/ITGmania 歌曲文件夹（.sm、音频、封面、预览）。面向节奏游戏玩家与谱面创作者。提供 CLI、桌面应用（Windows/macOS/Linux 安装包）与便携包，内置 Beat This! 节拍跟踪（librosa 回退），生成后可 100% 离线运行；另含数据集准备与训练评估脚本，支持 Google Colab 远程 GPU/TPU 训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段 PyTorch 架构：节拍对齐步点放置 + 自回归箭头选择
- 直接导出含五档难度的可游玩 StepMania/ITGmania 歌曲文件夹
- 内置 Beat This! 节拍跟踪，librosa 回退
- CLI、GUI 与原生桌面安装包多种使用方式，离线推理

## 适用场景

- 把喜欢的歌曲一键变成可玩的 ITG pad 谱面
- 为 StepMania 整合包批量生成多难度歌曲文件夹
- 在自己收集的 StepMania 谱包上训练和评估模型

## 场景标签

 · 领域:游戏/音乐生成

## 证据(README 行号)

> L5: **Turn any song into playable, multi-difficulty StepMania / ITGmania pad charts directly from raw audio.**
> L23: |**Two-stage PyTorch stack**|Beat-aligned self-supervised audio & stem step placement → symmetry-aware autoregressi

## 星数曲线

```mermaid
xychart-beta
    title "cpuguy96/StepCOVNet 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-27 22 → 2026-12-26 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `81d5ccc48952` · [字段定义](../../DATASET.md)*
