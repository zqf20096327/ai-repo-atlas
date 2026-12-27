# cpuguy96/StepCOVNet

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/cpuguy96/StepCOVNet) · [官网](https://stepcov.net) · 个人维护

**从任意歌曲音频生成 StepMania/ITGmania 可游玩谱面**

以 PyTorch 两阶段流水线直接从原始音频生成节奏游戏谱面：第一阶段做节拍对齐的音符落点预测，第二阶段用对称感知自回归模型选择箭头方向；内置 Beat This! 节拍跟踪（librosa 回退）与 champion/fast 预设，输出含 .sm 文件、音频、封面与 Beginner–Challenge 难度的完整歌曲文件夹。提供 CLI、GUI、桌面安装包（Windows/macOS/Linux）及训练评测脚本，模型检查点支持自动下载与 SHA-256 校验。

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

- 两阶段 PyTorch 架构：落点预测 + 对称感知自回归箭头选择
- 一次导出 5 难度（Beginner–Challenge）可直接游玩的歌曲文件夹
- 内置 Beat This! 节拍跟踪与 librosa 回退，推理零配置
- 桌面版离线运行，自动适配 CUDA/MPS/CPU

## 适用场景

- 把自己的歌曲转成 StepMania/ITGmania 谱面来玩
- 为节奏游戏社区批量生成多难度谱面包
- 在 Colab GPU/TPU 上训练和评测谱面生成模型

## 场景标签

 · 领域:游戏/生成式 AI

## 证据(README 行号)

> L5: **Turn any song into playable, multi-difficulty StepMania / ITGmania pad charts directly from raw audio.**
> L23: |**Two-stage PyTorch stack**|Beat-aligned self-supervised audio & stem step placement → symmetry-aware autoregressi

## 星数曲线

```mermaid
xychart-beta
    title "cpuguy96/StepCOVNet 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-28 22 → 2026-12-27 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9be3ad9a3ec1` · [字段定义](../../DATASET.md)*
