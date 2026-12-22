# SlassGear/rift-frame

⭐ 95 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/SlassGear/rift-frame) · [官网](https://slassgear.com) · 个人维护 · 中文 README

**给独立游戏开发者的离线像素角色八向动画生成工坊**

面向独立游戏开发者的开源离线优先桌面应用（Electron，Windows/Linux），把角色参考校准为八向走跑、待机与游戏就绪像素序列帧。流程覆盖参考管理、动作生成、抠图、真像素采样、色板后处理与图集导出，并附独立 Python CLI 支持批处理与法线/材质蒙版。生成依赖本地双引擎（ComfyUI 或原生 CUDA tela）复用同一套权重，完整 H3 权重约 50.92 GB；无 GPU 时可预览、加工与导出内置五套离线示例，但无法生成新动作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双本地推理引擎（ComfyUI / 原生 CUDA tela）复用同一套权重，最低 6 GB 显存
- 参考视频动作驱动（SDPose / RT-DETR / FunControlNet 骨骼提取或直驱）
- 纯 NumPy 色板归并与 64/128/256 像素输出，导出图集 PNG、WebP 与 Godot 元数据
- 五套内置离线角色预设，零 GPU 可预览、加工与导出

## 适用场景

- 为独立游戏生成角色八向走跑与待机序列帧
- 从参考视频提取骨骼驱动角色动作
- 导出 Godot 可用的图集与 character.json 元数据
- 离线批量生产法线与材质蒙版

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L22: **Rift Frame** 是一款面向独立游戏开发者的**开源、离线优先像素角色动画桌面工坊**，支持 Windows 与 Linux。在无限制作画布上完成角色参考管理、八向走跑与独立动作生成、抠图、真像素采样、色板后处理、逐帧
> L29: - **双本地推理引擎，一套权重**：支持标准 **ComfyUI** 与原生 CUDA **tela**（支持显存／内存上限配置，低至 6 GB 显存可运行），均复用同一套本地权重。
> L31: - **参考视频动作驱动**：支持从参考视频提取骨骼（SDPose / RT-DETR / FunControlNet）或使用参考视频直驱，并支持半速去拖影。

## 星数曲线

```mermaid
xychart-beta
    title "SlassGear/rift-frame 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 94 --> 96
    line [95, 95]
```

2026-12-21 95 → 2026-12-22 95（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0463ad87c19c` · [字段定义](../../DATASET.md)*
