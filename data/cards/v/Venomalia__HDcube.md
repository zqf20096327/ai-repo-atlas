# Venomalia/HDcube

⭐ 85 · NOASSERTION · 推送 2026-10-31 · [GitHub](https://github.com/Venomalia/HDcube) · 个人维护

**面向 GameCube/Wii 纹理放大修复的 ESRGAN 模型**

一个专为 GameCube 和 Wii 纹理放大与修复训练的 ESRGAN 模型集合，也可用于同期主机（如 PS2、Xbox）及 PC 游戏纹理。模型支持 GameCube/Wii 硬件支持的图像格式，可去除 CMPR 块压缩伪影、调色板错误、最多 8bit 色深与 1bit alpha 的色彩损失。README 提供多个版本（ESRGAN/Real-ESRGAN/DAT 架构、2x/4x 缩放），通过 Release 下载，推荐在 chaiNNer 图形节点工具中运行，并建议单独放大 alpha 通道以获得更好质量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专门针对 GameCube/Wii 纹理训练的 ESRGAN 模型
- 可去除 CMPR (DXT1/BC1) 压缩伪影与调色板错误
- 提供 2x/4x 多版本模型（ESRGAN/Real-ESRGAN/DAT）
- 推荐 chaiNNer 节点式图形界面运行

## 适用场景

- 将 Dolphin 模拟器中 GameCube/Wii 游戏纹理高清化
- 修复老游戏纹理的压缩伪影与色彩损失
- 处理同期 PS2/Xbox/PC 游戏纹理的放大

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L2: This is an ESRGAN model trained specifically for upscaling and restoration of GameCube and Wii textures, but it can 
> L10: I recommend chaiNNer, which offers a graphical user interface and is based on a node system that can be used to sol

## 星数曲线

```mermaid
xychart-beta
    title "Venomalia/HDcube 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-29"]
    y-axis "stars" 80 --> 86
    line [81, 82, 83, 81, 84, 85, 85]
```

2026-10-27 81 → 2026-11-29 85（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dd4c14cee0ce` · [字段定义](../../DATASET.md)*
