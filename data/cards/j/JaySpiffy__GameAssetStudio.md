# JaySpiffy/GameAssetStudio

⭐ 619 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/JaySpiffy/GameAssetStudio) · [官网](https://spiffyassetstudio.com) · 个人维护

**本地运行的 2D 游戏美术生成工具：精灵图、动画、音效一站式**

在本地 PC 上运行的 2D 游戏美术生产工具，覆盖文本生成精灵图、透明抠图、关键帧动画、Wan 2.2 视频动画、47-tile autotile 地形、UI/HUD 布局、法线/发光贴图光照，以及 SFX、语音克隆与循环音乐生成，支持 Godot 4 与 Unity 导出，并提供 127 个 stdio MCP 工具供 Claude Code、Cursor 等 agent 驱动。通过 Docker Compose 运行 ComfyUI 后端，本地生成需 Windows(WSL2) 或 Linux 加 NVIDIA GPU；低配或 macOS/AMD 可指向远程 ComfyUI 服务器。社区版以 ZIP 安装包发布，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文本生成精灵图、4/8 方向 turnaround 与模块化 2D 骨骼绑定
- Keyframe Sprite Mode 15 种动作与 Single-Frame Reroll 单帧修复
- Audio Studio 提供 SFX、零样本语音克隆与循环音乐生成
- 127 个 MCP 工具可由 agent 端到端驱动整个工作流

## 适用场景

- 为独立游戏生成像素风角色精灵与动画帧
- 生成 autotile 地形图集并拼装可玩 2D 场景
- 为游戏角色生成情绪语音与循环背景音乐
- 导出适配 Godot 4 / Unity 的美术资源

## 场景标签

`图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3:  Create sprites, animate characters and build 2D worlds on your own PC.
> L115:  - Text-to-sprite (`Qwen-Image-2512`), GPU `BiRefNet` transparent RGBA cutouts, halo/matte cleanup, and OKLab pale
> L132: 7. **AI Agent Native (`127` Stdio MCP Tools + Bundled Skills)**

## 星数曲线

```mermaid
xychart-beta
    title "JaySpiffy/GameAssetStudio 星数(近 24 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 671
    line [33, 186, 258, 311, 363, 377, 391, 414, 424, 437, 456, 526, 545, 548, 551, 554, 562, 564, 576, 598, 608, 612, 613, 613]
```

2026-12-07 33 → 2027-01-02 613（+580）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `59a85def79a5` · [字段定义](../../DATASET.md)*
