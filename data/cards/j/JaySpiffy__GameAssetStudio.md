# JaySpiffy/GameAssetStudio

⭐ 391 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/JaySpiffy/GameAssetStudio) · [官网](https://spiffyassetstudio.com) · 个人维护

**本地 2D 游戏资产生成套件：从角色到动画/瓦片/音频直出 Godot/Unity**

在本地 GPU 上运行的开源 2D 与 2.5D 游戏资产生产套件：文本生成精灵图、4/8 方向动画（Wan 2.2 / MiniMax H3 可插拔视频后端）、47-tile 自动瓦片、法线贴图光照、模块化骨骼绑定、SFX/语音/音乐生成，以及导出到 Godot 4 / Unity / LDtk / Tiled / Aseprite 的引擎包与 Godot 4 实时同步插件。通过 docker-compose 提供 ComfyUI 后端与 UI，需 NVIDIA 12 GB+ VRAM；无 GPU 机器可用 remote 模式连接云端 ComfyUI，本地仍保留 126 个 MCP 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本到精灵、11-pose 套件、2dir/4dir/8dir turnaround 与模块化骨骼绑定
- 可插拔视频后端（wan2.2 / minimax_h3 / ltx_video / 自定义 ComfyUI 工作流 JSON）生成精灵动画并同步音频
- 126 个 stdio MCP 工具与 skills，可由 MCP 兼容编码代理端到端驱动
- 导出 Godot 4 SpriteFrames/TileSet、Unity 2D 切片与 LDtk/Tiled 关卡工程

## 适用场景

- 独立开发者在本地 GPU 上批量生成角色精灵与行走动画
- 用 47-tile 自动瓦片搭建无缝 2D 地形并组装可玩场景
- 通过 MCP 让 AI 编码代理直接操作资产生成流水线
- 导出引擎可用的资源包并在 Godot 4 中实时同步迭代

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: Open-source local 2D & 2.5D game asset production suite: hero sprites, 4/8-dir `Wan 2.2` & `MiniMax H3` (with synced
> L55: 7. **AI Agent Native (`126` Stdio MCP Tools + Bundled Skills)**

## 星数曲线

```mermaid
xychart-beta
    title "JaySpiffy/GameAssetStudio 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 0 --> 411
    line [33, 186, 258, 311, 363, 377]
```

2026-12-07 33 → 2026-12-14 377（+344）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `60937af4a0a0` · [字段定义](../../DATASET.md)*
