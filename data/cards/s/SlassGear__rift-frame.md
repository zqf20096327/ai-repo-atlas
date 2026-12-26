# SlassGear/rift-frame

⭐ 115 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/SlassGear/rift-frame) · [官网](https://slassgear.com) · 个人维护 · 中文 README

**给独立游戏开发者的离线像素角色动画生成工坊**

面向独立游戏开发者的离线优先像素角色动画桌面工坊（Windows/Linux，Electron 构建），在无限制作画布上完成角色参考管理、八向走跑与动作生成、抠图、像素采样、色板后处理与游戏图集导出。生成由本地双引擎（ComfyUI 或原生 CUDA 的 tela）执行，共享同一套约 50 GB 权重；无显卡时可改用 MiniMax H3 或魔搭 API。桌面版每项功能均有对应 rift-frame 命令，并附 Agent Skill 供 AI 代理驱动。采用 FSL-1.1-MIT 许可，2 年后自动转 MIT。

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

- 双本地推理引擎（ComfyUI / CUDA tela），低至 6 GB 显存可运行
- 从参考视频提取骨骼（SDPose / RT-DETR / FunControlView）或直驱生成动作
- 导出透明 PNG 序列、图集、WebP、Godot 友好的 metadata.json 与 SHA256SUMS
- 每项桌面功能对应 rift-frame 命令，附带可被 Claude Code / Codex 使用的 Agent Skill

## 适用场景

- 为独立游戏生成八向走跑与待机像素序列帧
- 把参考视频中的动作转成游戏可用的精灵图集
- 无 GPU 时通过 H3 API 生成动画并导出到 Godot
- 让 AI 代理通过命令行完成从参考图到图集的流程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L22: **Rift Frame** 是一款面向独立游戏开发者的**离线优先像素角色动画桌面工坊**，支持 Windows 与 Linux，**Fair Source（源码可见）· 免费商用 · 禁止收费倒卖、套壳竞品和收费托管**。在无
> L29: - **双本地推理引擎，一套权重**：支持标准 **ComfyUI** 与原生 CUDA **tela**（支持显存／内存上限配置，低至 6 GB 显存可运行；RTX 20 系为 Beta），均复用同一套本地权重；没有合适的显卡时
> L24: A Fair Source (source-available), offline-first desktop workshop (Windows & Linux), free for personal and commercia

## 星数曲线

```mermaid
xychart-beta
    title "SlassGear/rift-frame 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 93 --> 117
    line [95, 97, 103, 104, 115]
```

2026-12-21 95 → 2026-12-26 115（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `c2a8fa21367b` · [字段定义](../../DATASET.md)*
