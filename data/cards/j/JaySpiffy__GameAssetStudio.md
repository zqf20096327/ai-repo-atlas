# JaySpiffy/GameAssetStudio

⭐ 608 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/JaySpiffy/GameAssetStudio) · [官网](https://spiffyassetstudio.com) · 个人维护

**本地 AI 生成 2D 游戏美术素材的桌面工作室**

在本地 PC 上运行的 2D 游戏美术生成工具，覆盖文本生成精灵图、透明抠图、4/8 方向角色套件、关键帧动画与 Wan 2.2 视频、47-tile autotile 地形、UI 套件、法线/自发光贴图光照，以及音效、语音克隆与循环音乐。通过 Docker Compose 运行，Windows 提供安装向导 ZIP；本地神经生成需 NVIDIA GPU（12GB+ VRAM，动画建议 16GB+），macOS/AMD/低显存可连远程 ComfyUI 服务器。提供 127 个 MCP 工具供 Claude Code、Cursor 等 agent 驱动，导出 Godot 4 与 Unity 格式，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本生成精灵图、抠图、11 姿态角色套件与 2D 骨骼装配
- Wan 2.2 视频动画、单帧重掷修复与 47-tile autotile 地形
- 音频工作室：SFX、零样本语音克隆、循环音乐，VRAM 互斥加载
- 127 个 Stdio MCP 工具，可被 Claude Code/Cursor 等驱动

## 适用场景

- 为独立游戏批量生成角色精灵与动画帧
- 生成地形 autotile 与 UI 套件并导出到 Godot 4/Unity
- 用 AI agent 通过 MCP 工具端到端驱动素材生产流程
- 在本地 GPU 上生成带情感语音与音乐的过场内容

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L105: Most AI game-art scripts stop at generating raw square PNGs. **Spiffy Asset Studio** handles the entire production
> L125: 7. **AI Agent Native (`127` Stdio MCP Tools + Bundled Skills)**
> L139: > **Note:** Local neural generation requires **Windows (WSL2 Docker Desktop) or Linux** with NVIDIA Container Tool

## 星数曲线

```mermaid
xychart-beta
    title "JaySpiffy/GameAssetStudio 星数(近 21 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 665
    line [33, 186, 258, 311, 363, 377, 391, 414, 424, 437, 456, 526, 545, 548, 551, 554, 562, 564, 576, 598, 608]
```

2026-12-07 33 → 2026-12-30 608（+575）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e3413022a5d1` · [字段定义](../../DATASET.md)*
