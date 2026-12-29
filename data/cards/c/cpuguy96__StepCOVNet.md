# cpuguy96/StepCOVNet

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/cpuguy96/StepCOVNet) · [官网](https://stepcov.net) · 个人维护

**从任意歌曲音频生成 StepMania/ITGmania 可玩谱面的深度学习工具**

基于两阶段 PyTorch 模型的谱面生成工具：第一阶段做节拍对齐的自监督音频步点放置，第二阶段用对称感知自回归模型选择箭头方向，输出含 Beginner–Challenge 五难度、音频、封面与预览的完整 StepMania/ITGmania 歌曲文件夹。内置 Beat This! 节拍追踪（librosa 回退）、champion/fast 预设权重自动下载并 SHA-256 校验。提供 CLI、GUI 与桌面安装包（Windows .msix/.exe、macOS .dmg、Linux .AppImage、便携 .zip），首次运行后可 100% 离线推理。另附数据预处理与训练/评估脚本及 Colab 远程训练脚本。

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

- 两阶段 PyTorch 架构：音频步点放置 + 自回归箭头选择
- CLI 一条命令导出五难度可直接游玩的歌曲文件夹
- 权重自动下载并做 SHA-256 校验，支持离线运行
- 桌面应用覆盖 Windows/macOS/Linux，含便携版构建脚本

## 适用场景

- 把喜欢的歌曲一键转成 StepMania 谱面开玩
- 为节奏游戏社区批量生成多难度谱面包
- 基于自有 StepMania 曲包训练和评估模型

## 场景标签

 · 领域:游戏/音频内容生成

## 证据(README 行号)

> L5: **Turn any song into playable, multi-difficulty StepMania / ITGmania pad charts directly from raw audio.**
> L23: |**Two-stage PyTorch stack**|Beat-aligned self-supervised audio & stem step placement → symmetry-aware autoregressi

## 星数曲线

```mermaid
xychart-beta
    title "cpuguy96/StepCOVNet 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-30 22 → 2026-12-29 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `91336587aa51` · [字段定义](../../DATASET.md)*
