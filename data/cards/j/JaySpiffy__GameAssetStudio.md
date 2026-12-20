# JaySpiffy/GameAssetStudio

⭐ 526 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/JaySpiffy/GameAssetStudio) · [官网](https://spiffyassetstudio.com) · 个人维护

**给游戏开发者用的本地 GPU 生成 2D 素材工作台**

开源本地 2D/2.5D 游戏素材生成套件：文本生成精灵、Wan 2.2/MiniMax H3 动画、47-tile autotiles、法线贴图光照、模块化骨骼绑定、游戏音效/语音/音乐生成，并支持 Godot 4 与 Unity 导出及 127 个 MCP 工具供 agent 调用。通过 Docker Compose 在消费级 NVIDIA GPU（12-16GB+ VRAM）上运行，低配或 AMD/macOS 可指向远程 ComfyUI 服务以 CPU 运行导出与 MCP 部分。MIT 许可，无 API 订阅费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文本生成精灵与 4/8 向 turnaround（Qwen-Image 系列模型）
- Wan 2.2 / MiniMax H3 动画与可插拔 ComfyUI 工作流
- 47-tile autotiles、法线/粗糙度/自发光贴图合成
- 127 个 Stdio MCP 工具可由 Claude Code、Cursor 等 agent 驱动

## 适用场景

- 本地生成角色精灵与动画并导出到 Godot 4 或 Unity
- 批量产出 autotile 地形、UI 套件与 HUD 布局
- 生成游戏音效、语音与循环音乐并同步到动画时间轴
- 通过 MCP 让 AI agent 端到端操作素材生产流程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L24: **Generate a character, turn it into animated sprites, and export it straight to Godot 4 or Unity — 100% locally on
> L26: Open-source local 2D & 2.5D game asset production suite: hero sprites, 4/8-dir `Wan 2.2` & `MiniMax H3` (with synce

## 星数曲线

```mermaid
xychart-beta
    title "JaySpiffy/GameAssetStudio 星数(近 12 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 0 --> 575
    line [33, 186, 258, 311, 363, 377, 391, 414, 424, 437, 456, 526]
```

2026-12-07 33 → 2026-12-20 526（+493）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8954e41f0d0b` · [字段定义](../../DATASET.md)*
