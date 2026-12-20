# cpuguy96/StepCOVNet

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/cpuguy96/StepCOVNet) · 个人维护

**将任意歌曲音频生成 StepMania 多难度踏板谱面的深度学习工具**

基于两阶段 PyTorch 模型栈：第一级 Tri-SSL 特征做节拍对齐的步点放置，第二级 Klein-4 等变自回归模型选择箭头，从原始音频直接输出可玩的 StepMania/ITGmania 歌曲文件夹（.sm 文件、音频、封面、Beginner–Challenge 五难度）。内置 Beat This! 节拍追踪（librosa 回退）、版本化预设、SHA-256 校验的检查点自动下载，提供 CLI、桌面 GUI 与预构建 Windows 可执行文件。面向节奏游戏玩家与谱面创作者。训练与评估流程另附数据预处理与 Colab 远程脚本。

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

- 从原始音频直接导出含 5 个难度的可播放歌曲文件夹（.sm+音频+封面+预览）
- 两阶段模型：Tri-SSL 步点放置 + Klein-4 等变自回归箭头选择
- CLI、桌面 GUI、Windows 预构建可执行文件三种运行方式
- 支持 cuda/tpu/mps/cpu 多设备与低显存 fast 预设

## 适用场景

- 把自己喜欢的歌转成 StepMania/ITGmania 可玩谱面
- 为踏板游玩批量生成多难度曲包
- 在 Colab GPU/TPU 上训练自己的谱面生成模型

## 场景标签

 · 领域:游戏/音频内容生成

## 证据(README 行号)

> L3: **Turn any song into playable, multi-difficulty StepMania / ITGmania pad charts directly from raw audio.**
> L21: |**Two-stage PyTorch stack**|Beat-aligned Tri-SSL + `.stems48` step placement → Klein-4 equivariant autoregressive 

## 星数曲线

```mermaid
xychart-beta
    title "cpuguy96/StepCOVNet 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-21 22 → 2026-12-20 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d4e15c1a7fe7` · [字段定义](../../DATASET.md)*
