# whoashish115/meloryn-world

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/whoashish115/meloryn-world) · 个人维护

**180M 扩散世界模型逐帧生成的像素风平台跳跃游戏**

Meloryn 包含一个原创 2D 平台游戏（8 个世界、最终 Boss）以及在其上训练的动作条件世界模型：给定前 31 帧和按键，模型生成下一帧，循环运行时整个关卡在网络内游玩、无游戏引擎。模型为 180M 参数扩散 transformer（ST-DiT）加 1.7M 调色板 tokenizer，训练数据由游戏实时生成（9,500 万帧，无存储数据集）。仓库提供游戏本体、训练脚本（单张 RunPod H100 全流程）、评测套件 `wm.evaluate` 与浏览器演示。RTX 3050 上约 10 FPS 推理；训练约 38 H100 小时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 180M 参数扩散 transformer + 调色板 tokenizer，逐帧生成像素画面
- 训练数据由游戏实时生成（9,500 万帧，无存储数据集）
- KV 缓存 + 2 步去噪 + CUDA graph 的快速推理路径
- 提供训练流水线脚本（RunPod H100）、评测套件与浏览器演示

## 适用场景

- 在浏览器里游玩完全由神经网络生成的关卡
- 复现整个训练流程（tokenizer、coarse/fine 两阶段、评测）
- 研究动作条件世界模型与 diffusion forcing 训练方法
- 用评测套件度量多帧像素精度与按键反应保真度

## 场景标签

`模型评测` `视频生成` `图像生成` · 领域:评测与运维

## 证据(README 行号)

> L18: Meloryn is an original 2D platformer (heroine Lumi, eight worlds, a final boss) and an action-conditioned world mod
> L19: trained on it. Given the last 31 frames and the button being pressed, the model generates the next frame. Run in a
> L20: loop, a whole level is played inside the network with no game engine running.

## 星数曲线

```mermaid
xychart-beta
    title "whoashish115/meloryn-world 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 8 --> 16
    line [9, 13, 15]
```

2026-12-26 9 → 2026-12-28 15（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `546df7e4b3c0` · [字段定义](../../DATASET.md)*
