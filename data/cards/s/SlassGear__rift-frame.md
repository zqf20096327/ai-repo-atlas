# SlassGear/rift-frame

⭐ 103 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/SlassGear/rift-frame) · [官网](https://slassgear.com) · 个人维护 · 中文 README

**独立游戏开发者的离线像素角色动画工坊，生成八向序列帧**

面向独立游戏开发者的开源离线桌面工坊（Electron，Windows/Linux），在制作画布上完成角色参考管理、八向走跑与动作生成、抠图、真像素采样、色板后处理与图集导出。生成走双本地引擎（ComfyUI 或原生 CUDA 的 tela，同一套权重），无显卡时可填 key 使用 H3 API；完整 H3 权重约 50.92 GB，低至 6 GB 显存可运行。每项功能对应 rift-frame 命令，附带 Agent Skill 供 AI 代理驱动；桌面版与 CLI 不能同时使用同一份数据。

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

- 双本地推理引擎：ComfyUI 与原生 CUDA tela 复用同一套权重
- 支持参考视频骨骼提取驱动（SDPose / RT-DETR / FunControlNet）
- 全部功能有对应 rift-frame 命令并附带 Agent Skill
- 导出透明 PNG 序列、图集、动态 WebP 与 Godot 友好元数据

## 适用场景

- 为独立游戏生成角色八向走跑与待机像素序列帧
- 把参考视频动作转成游戏可用的精灵图集
- 通过 Claude Code 等 AI 代理代为完成从参考图到图集的全流程
- 无 GPU 环境下用内置离线示例体验加工与导出

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L22: **Rift Frame** 是一款面向独立游戏开发者的**开源、离线优先像素角色动画桌面工坊**，支持 Windows 与 Linux。在无限制作画布上完成角色参考管理、八向走跑与独立动作生成、抠图、真像素采样、色板后处理、逐帧
> L29: - **双本地推理引擎，一套权重**：支持标准 **ComfyUI** 与原生 CUDA **tela**（支持显存／内存上限配置，低至 6 GB 显存可运行），均复用同一套本地权重；没有合适的显卡时，也可以填自己的 key 使用
> L58: Claude Code、Codex 等 AI 代理可以通过 `rift-frame` 命令完成从参考图到图集的全部步骤。

## 星数曲线

```mermaid
xychart-beta
    title "SlassGear/rift-frame 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 94 --> 104
    line [95, 97, 103]
```

2026-12-21 95 → 2026-12-24 103（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d0b7f19f0690` · [字段定义](../../DATASET.md)*
