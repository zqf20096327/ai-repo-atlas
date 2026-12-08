# JaySpiffy/GameAssetStudio

⭐ 186 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/JaySpiffy/GameAssetStudio) · 个人维护

**本地运行的 2D/2.5D 游戏资产生成工作台，含 MCP 工具**

本地运行的开源游戏资产制作套件：通过 ComfyUI 视频工作流生成精灵图、4/8 方向动画、47-tile autotile 地形、UI 套件与游戏音效/语音/音乐，并提供 Godot 4 实时同步插件与 Unity/LDtk/Tiled 导出。面向独立游戏开发者与美术，依赖消费级 NVIDIA GPU（12-16GB+ VRAM），以 docker compose 启动多容器栈，另提供 126 个 stdio MCP 工具供编码 Agent 驱动整个流程。可选 SFX 模型受社区/研究许可限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地生成精灵、4/8 方向动画与同步立体声动画（Wan 2.2 / MiniMax H3 / LTX-Video 可插拔后端）
- 126 个零依赖 stdio MCP 工具，可由 Claude Code、Cursor 等编码 Agent 驱动
- Godot 4 一键实时同步插件与 Unity/LDtk/Tiled/Aseprite 导出
- 音频工作室：SFX、零样本语音克隆与循环音乐，GPU VRAM 互斥管理

## 适用场景

- 为独立游戏批量生成角色精灵与动画帧序列
- 生成无缝地形瓦片与自动拼接的 47-tile autotile 图集
- 通过 MCP 让 AI 编码代理端到端操作资产生产流程
- 在 Godot 4 项目中实时同步更新游戏资产

## 场景标签

`图像生成` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Open-source, subscription-free local 2D & 2.5D game asset production suite — sprites, 4/8-dir `Wan 2.2` & `MiniMax
> L26: Most AI game-art scripts stop at generating raw square PNGs. **Game Asset Studio** handles the entire production pi
> L43: 7. **AI Agent Native (`126` Stdio MCP Tools + Bundled Skills)**

## 星数曲线

```mermaid
xychart-beta
    title "JaySpiffy/GameAssetStudio 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-07 33 → 2026-12-08 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e2a8222faae0` · [字段定义](../../DATASET.md)*
