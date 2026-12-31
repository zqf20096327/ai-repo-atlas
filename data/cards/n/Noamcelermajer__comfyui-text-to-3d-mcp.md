# Noamcelermajer/comfyui-text-to-3d-mcp

⭐ 4 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/Noamcelermajer/comfyui-text-to-3d-mcp) · 个人维护

**游戏开发者用本地 GPU 将文本生成为游戏就绪 3D 模型**

基于 ComfyUI 的本地文本转 3D 资产工具，通过 MCP server（7 个工具）与 Agent Skill 接入编码代理，流程为文本→概念图→低多边形 .glb（含 PBR 纹理）→网格检查→预览渲染。提供 native（TRELLIS.2/Pixal3D）与 UltraTex 两条管线及 fast/standard/max 预设，网格检查失败自动重试，管线以 JSON profile 定义无需改代码。要求 NVIDIA GPU 至少 8 GB VRAM、约 70 GB 磁盘，依赖 ComfyUI 0.45+ 与 Blender 4.0+。MIT 许可，全部生成本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server 提供 7 个工具，支持后台任务与轮询
- JSON profile 定义管线，换模型无需改代码
- 网格检查针对真实失败模式自动重试
- fast/standard/max 预设与五级自定义配置

## 适用场景

- 为游戏项目批量生成道具与角色的低多边形模型
- 在本地 GPU 上替代按次收费的云端 text-to-3D 服务
- 通过编码代理一句话生成含概念图与预览的完整 3D 资产

## 场景标签

 · 领域:游戏开发/3D 生成

## 证据(README 行号)

> L3: **Turn a sentence into a game-ready 3D model on your own GPU.** Free, private and offline:
> L51: - **MCP server** - 7 tools (`list_profiles`, `generate_image`, `generate_asset`, `get_job`,
> L57: - **Works with** Claude Code, Claude Desktop, Codex, and any other MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "Noamcelermajer/comfyui-text-to-3d-mcp 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8bb35d343f0e` · [字段定义](../../DATASET.md)*
