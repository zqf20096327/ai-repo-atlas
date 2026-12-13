# JaySpiffy/GameAssetStudio

⭐ 363 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/JaySpiffy/GameAssetStudio) · 个人维护

**本地 2D 游戏资产生成套件：精灵图/动画/音频直出引擎**

本地运行的 2D 与 2.5D 游戏资产生产套件，覆盖文本生成精灵图、4/8 方向角色动画、47-tile 自动地形、法线贴图光照、骨骼装配、SFX/语音/循环音乐生成，并导出到 Godot 4/Unity/LDtk/Tiled，含 Godot 4 实时同步插件。动画后端可插拔（Wan 2.2、MiniMax H3、LTX-Video 或自定义 ComfyUI 工作流 JSON）。通过 docker-compose 在 NVIDIA 消费级 GPU（12-16 GB+ VRAM）上运行，另提供 126 个 stdio MCP 工具供编码 agent 驱动全流程。低配机器可用 remote 模式指向云端 ComfyUI。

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

- 可插拔本地视频后端：Wan 2.2 / MiniMax H3（含同步 32 kHz 音频）/ LTX-Video / 自定义 ComfyUI 工作流
- 126 个零依赖 stdio MCP 工具，可由编码 agent 端到端驱动
- 导出 Godot 4 SpriteFrames/TileSet 与 1-Click 实时同步插件、Unity 2D、LDtk/Tiled/Aseprite 包
- 运行时自动检测 GPU 架构并提供 blackwell/starter/lite/remote 四种预设

## 适用场景

- 为独立游戏批量生成角色精灵动画并直接导入 Godot 4
- 用 MCP 工具让 AI agent 自动化资产生成管线
- 在消费级 GPU 上本地生成带音效与语音的游戏素材

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Open-source local 2D & 2.5D game asset production suite: hero sprites, 4/8-dir `Wan 2.2` & `MiniMax H3` (with synced
> L53: 7. **AI Agent Native (`126` Stdio MCP Tools + Bundled Skills)**
> L67: > **Note:** Local neural generation requires **Windows (WSL2 Docker Desktop) or Linux** with NVIDIA Container Toolk

## 星数曲线

```mermaid
xychart-beta
    title "JaySpiffy/GameAssetStudio 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 0 --> 396
    line [33, 186, 258, 311, 363]
```

2026-12-07 33 → 2026-12-13 363（+330）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `29a67c408811` · [字段定义](../../DATASET.md)*
