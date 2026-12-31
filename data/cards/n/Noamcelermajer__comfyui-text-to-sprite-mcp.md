# Noamcelermajer/comfyui-text-to-sprite-mcp

⭐ 17 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/Noamcelermajer/comfyui-text-to-sprite-mcp) · 个人维护

**为游戏开发者在本机 GPU 上生成 2D 美术资产的 MCP 服务器**

基于 ComfyUI 的本地文生 2D 游戏资产工具，通过 MCP 服务器（9 个工具）与 CLI 供编码代理或命令行调用。提供 sprite/icon/pixel_sprite/character/turnaround/animation/tile/portrait/vfx/animate_pixel 等资产档案，输出带 TexturePacker/Phaser JSON 图集的精灵表；内置像素网格还原（边缘轮廓单元格检测、OKLab 调色板匹配）、命名调色板与整游冻结调色板、CLIP 排序的多候选机制。要求 NVIDIA GPU 8GB+ VRAM，默认模型均可商用许可。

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

- 真像素网格还原：单元格检测 + OKLab 调色板匹配，支持 PICO-8/NES 等命名调色板
- 4/8 方向转身图与动画精灵表，附带 TexturePacker/Phaser JSON 图集
- Best of N 多候选生成，按 CLIP 相似度与质量检查排序
- 从描述动画化已有像素精灵，帧锁定原网格与调色板

## 适用场景

- 为独立游戏批量生成道具、图标、角色与瓦片贴图
- 让 Claude Code/Codex 等代理在开发流程中直接产出游戏美术
- 为 2D 光照系统生成法线贴图
- 把已有像素角色扩展成多方向转身图与动画帧

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: MCP server
> L141: with a preview image the agent looks at. The MCP server has 9 tools: `list_profiles`,
> L3: **Turn a sentence into game-ready 2D art on your own GPU.** Free, private and offline:

## 星数曲线

```mermaid
xychart-beta
    title "Noamcelermajer/comfyui-text-to-sprite-mcp 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 18
    line [4, 5, 6, 7, 8, 10, 12, 13, 14, 16, 17, 17]
```

2026-12-02 4 → 2026-12-31 17（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0de4ff2617e4` · [字段定义](../../DATASET.md)*
