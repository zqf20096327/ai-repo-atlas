# JaySpiffy/GameAssetStudio

⭐ 424 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/JaySpiffy/GameAssetStudio) · [官网](https://spiffyassetstudio.com) · 个人维护

**本地生成 2D 游戏美术资产的开源套件：精灵、动画、音频直出引擎**

开源本地 2D/2.5D 游戏资产生产套件（MIT 许可）：文本生成精灵（Qwen-Image）、Wan 2.2/MiniMax H3 四向/八向动画、47-tile autotile、法线贴图光照、SFX/语音/音乐生成，并导出 Godot 4、Unity、LDtk、Tiled 等引擎格式。通过 Docker Compose 部署 ComfyUI 与三个服务端口，在消费级 NVIDIA GPU（12–16 GB+ VRAM）上 100% 本地运行；另提供 126 个 MCP 工具供 Claude Code、Cursor 等 agent 驱动，并可指向云端 ComfyUI 以支持 macOS/AMD/低显存机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文本生成精灵、RGBA 抠图、11-pose 套件与 4/8-dir turnaround
- Wan 2.2 14B I2V 与可插拔本地视频后端（minimax_h3/ltx_video/自定义 ComfyUI 工作流）
- 音频工作室：SFX、零样本语音克隆（Qwen3-TTS/Chatterbox）与 ACE-Step 循环音乐
- 126 个零依赖 stdlib MCP 工具与配套 agent skills

## 适用场景

- 独立游戏开发者在本地 GPU 上生成角色精灵与动画
- 用 agent（Claude Code/Cursor）端到端驱动资产生产流程
- 把生成的动画、瓦片与音频一键导入 Godot 4 或 Unity 项目

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L20: **Generate a character, turn it into animated sprites, and export it straight to Godot 4 or Unity — 100% locally on
> L22: Open-source local 2D & 2.5D game asset production suite: hero sprites, 4/8-dir `Wan 2.2` & `MiniMax H3` (with synce
> L89: > **Note:** Local neural generation requires **Windows (WSL2 Docker Desktop) or Linux** with NVIDIA Container Toolk

## 星数曲线

```mermaid
xychart-beta
    title "JaySpiffy/GameAssetStudio 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 452
    line [33, 186, 258, 311, 363, 377, 391, 414]
```

2026-12-07 33 → 2026-12-16 414（+381）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e4db017bb046` · [字段定义](../../DATASET.md)*
