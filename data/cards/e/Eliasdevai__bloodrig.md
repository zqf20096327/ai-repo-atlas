# Eliasdevai/bloodrig

⭐ 12 · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Eliasdevai/bloodrig) · [官网](https://eliasdevai.github.io/bloodrig/) · 个人维护

**AI 写配方、秒级生成带骨骼动画的游戏 3D 模型的工具**

bloodrig 接收 JSON 格式的模型配方，校验后构建出带网格、骨骼、八种动画与材质的 3D 模型，输出 .glb、精灵图或网页查看器，适配 Blender、Godot、Unity、Three.js。AI（默认经 Claude Code，也可自定义 --ai 命令）负责生成配方，模型本身在本地确定性构建，无需依赖 Blender、Python 或 GPU。配方为可读文本，可手改、入 git、跨玩家传递。定位风格化模型，不做写实人物；Blood 语言处于 pre-alpha，版本钉在 v0.0.25。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 生成 JSON 配方，本地确定性构建，同一配方每次产出同一模型
- 输出 .glb 与精灵图，内置 idle/walk/run/attack 等 8 种动画
- 支持 WebAssembly 端构建与 Godot 4、Three.js 集成
- 单一程序零依赖，含物理约束校验与穿模检测，模型构建最快 0.11s

## 适用场景

- 游戏开发中按描述快速生成可用的角色与怪物模型
- 为 Godot / Three.js 项目提供玩家设备端的实时模型生成
- 不依赖 Blender 手写 JSON 配方定制武器、装备与生物

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: An AI writes a small recipe in JSON, bloodrig checks it and builds the model: mesh, bones, eight animations, materi
> L91: `make` uses Claude Code when it is installed. Another AI: `--ai "ollama run qwen3"` or `BLOODRIG_AI`; it gets the q
> L16: One program without dependencies. No Blender, no Python, no GPU farm.

## 星数曲线

```mermaid
xychart-beta
    title "Eliasdevai/bloodrig 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-31 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `960f0b8b6baf` · [字段定义](../../DATASET.md)*
