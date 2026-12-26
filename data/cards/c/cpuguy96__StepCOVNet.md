# cpuguy96/StepCOVNet

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/cpuguy96/StepCOVNet) · [官网](stepcov.net) · 个人维护

**把任意歌曲音频转成 StepMania 可玩谱面的深度学习工具**

输入音频（.mp3/.wav/.ogg/.flac），经两阶段 PyTorch 模型生成多难度 StepMania/ITGmania 谱面并导出含 .sm 文件、音频、封面与预览的完整歌曲文件夹。内置 Beat This! 节拍跟踪（librosa 回退），提供 champion/fast 预设、CLI、桌面 GUI 与 Windows 可执行文件；权重可自动下载或 SHA-256 校验拉取。含训练与评测脚本，支持 Colab GPU/TPU 远程训练。Apache 2.0 许可，Python 3.13+。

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

- 从原始音频直接生成 Beginner–Challenge 5 档难度谱面
- CLI/GUI/Windows .exe 三种运行方式，模型路径留空可自动下载权重
- 支持 cuda/tpu/xla/mps/cpu 多种计算设备
- 两阶段架构：节拍对齐的音符落点生成 + 自回归箭头选择

## 适用场景

- 把自己喜欢的歌曲一键转成 StepMania 谱面游玩
- 批量导出含封面与预览的可直接游玩歌曲文件夹
- 基于 StepMania 曲包数据训练/评测自己的谱面生成模型

## 场景标签

 · 领域:游戏/音乐 AI 生成

## 证据(README 行号)

> L3: **Turn any song into playable, multi-difficulty StepMania / ITGmania pad charts directly from raw audio.**
> L21: |**Two-stage PyTorch stack**|Beat-aligned self-supervised audio & stem step placement → symmetry-aware autoregressi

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e08904c7d60d` · [字段定义](../../DATASET.md)*
