# JaySpiffy/GameAssetStudio

⭐ 258 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/JaySpiffy/GameAssetStudio) · 个人维护

**本地 GPU 上的 2D 游戏资产生成套件，直出 Godot 4/Unity**

开源（MIT）的本地 2D/2.5D 游戏资产生成套件：文本生成精灵图、4/8 方向 Wan 2.2 与 MiniMax H3 动画（含 32 kHz 立体声）、47-tile autotile 地形、法线贴图光照、模块化骨骼绑定、SFX/语音/音乐生成、Godot 4 实时同步导出，并提供 126 个 MCP 工具供编码 Agent 端到端驱动。依赖 ComfyUI 容器化视频后端，本地神经生成需 NVIDIA 12 GB+ VRAM 的 Windows(WSL2)/Linux 环境，也可在 CPU 上运行编辑器并把生成指向远程 ComfyUI。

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

- 本地端到端管线：生成→抠图→动画→导出，无 API 配额与订阅费
- 可插拔视频后端：wan2.2/minimax_h3/ltx_video/自定义 ComfyUI Workflow JSON
- 126 个零依赖 Stdio MCP 工具，可由 Claude Code/Cursor 等驱动
- 多档 GPU 预设（blackwell/starter/lite/remote），自动检测 GPU 架构

## 适用场景

- 独立游戏开发者为 Godot 4 项目批量生成角色动画与地形瓦片
- 用编码 Agent 通过 MCP 工具自动执行美术资产生产流程
- 在无网络 API 的本地环境生成 SFX、配音与循环音乐

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Generate a character, turn it into animated sprites, and export it straight to Godot 4 or Unity — 100% locally on 
> L5: Open-source local 2D & 2.5D game asset production suite: hero sprites, 4/8-dir `Wan 2.2` & `MiniMax H3` (with synced
> L45: 7. **AI Agent Native (`126` Stdio MCP Tools + Bundled Skills)**

## 星数曲线

```mermaid
xychart-beta
    title "JaySpiffy/GameAssetStudio 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 11 --> 280
    line [33, 186, 258, 258]
```

2026-12-07 33 → 2026-12-11 258（+225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `949c5a58f895` · [字段定义](../../DATASET.md)*
